# PiHole + DNS over HTTPS

## Overview
This sets up PiHole for DNS-level ad/tracker blocking with encrypted upstream DNS via
DNS over HTTPS (DoH) using dnscrypt-proxy. Two containers run via Docker Compose:

1. **dnscrypt-proxy** - Built from source, forwards DNS queries to Cloudflare over HTTPS
2. **PiHole** - Intercepts spam, trackers, and malicious domains

To run it as a WireGuard VPN server on Azure, skip to [Azure quick start](#azure-quick-start):
one command builds the VM and everything on it. The sections before that cover running the
stack on a host you set up yourself.

## Requirements
- Docker and Docker Compose
- Port 53 available on the host (see below)

## Ubuntu: Free up port 53
```bash
sudo nano /etc/systemd/resolved.conf

# Uncomment and set:
DNSStubListener=no

# Save, then point the host at its real upstream resolver instead of the
# listener that was just turned off, and restart the service:
sudo ln -sf /run/systemd/resolve/resolv.conf /etc/resolv.conf
sudo systemctl restart systemd-resolved
```

## Setup
On first install, the Docker build needs DNS to pull images and clone repos. If this
machine is your network's DNS server and nothing is running yet, temporarily point the
system to an external resolver:
```bash
sudo sh -c 'echo "nameserver 1.1.1.1" > /etc/resolv.conf'
```

Then build and start:
```bash
git clone https://github.com/jbencina/vpn.git
cd vpn
docker compose build
docker compose up -d
```

Once the stack is running, restore the system DNS to point back at this machine
(`nameserver <this machine's IP>`) so all queries go through PiHole.

## Networking
Both containers run on a private `172.20.0.0/24` bridge network with static IPs, and PiHole
publishes ports 53 (TCP/UDP) and 8080 to the host. The admin page is at
`http://<host>:8080/admin`. `FTLCONF_webserver_port: '8080'` makes PiHole listen on that
port; without it a fresh PiHole listens on 80 and the published port reaches nothing.

PiHole is configured to use
dnscrypt-proxy (`172.20.0.3#5053`) as its upstream resolver via `FTLCONF_dns_upstreams`.
Because that setting comes from the environment, it is pinned and cannot be changed in the
admin UI — edit `docker-compose.yaml` to change upstreams.

Docker publishes these ports on every interface of the host, and host firewalls such as
`ufw` do not filter them. On a machine with a public IP address, block TCP/UDP 53 and TCP
8080 from the internet with a firewall in front of it (a cloud security group or your
router); otherwise it is a public DNS resolver with a public admin page.

`FTLCONF_dns_listeningMode: 'ALL'` is required in bridge mode. PiHole's default (`LOCAL`)
only answers clients on a subnet attached to its own interface, which is just
`172.20.0.0/24` inside the container, so LAN clients would be refused.

## Admin password
On first start, PiHole v6 generates a random admin/API password and logs it:
```bash
docker logs pihole 2>&1 | grep -i password
```
That line is only in the logs of the first container. Docker replaces the container on any
config change or update, and the logs go with it. The password itself is kept, as a hash in
`etc-pihole/pihole.toml`, so it cannot be read back. Once the log line is gone, set a new
password:
```bash
docker exec -it pihole pihole setpassword
```
To pin it in config instead, set `FTLCONF_webserver_api_password` in `docker-compose.yaml`.

## Updating
Run the update script to pull the latest PiHole image and rebuild dnscrypt-proxy from
the latest upstream release:
```bash
./update-server
```

## Azure quick start
`azure-up` builds a complete VPN server in any Azure region: a VM, a firewall, this
PiHole + dnscrypt-proxy stack, and a WireGuard server with one client.

Before the first run:
- install the [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli) and log
  in with `az login`
- have an SSH key at `~/.ssh/id_ed25519.pub`; if the key has a passphrase, load it first
  with `ssh-add`, because the script cannot stop to ask for it
- push the branch you are on: the VM clones this repo from GitHub

Then:
```bash
./azure-up westus3            # client is named "phone"
./azure-up westus3 tablet     # or pick the first client's name
```
The region is the short Azure name, such as `westus3` or `northeurope`;
`az account list-locations -o table` lists them. The script first checks that the VM size
is available there, which alone can take a minute or two, and creates nothing if it is not.
The whole run takes several minutes and ends with a health check and a QR code to scan in
the WireGuard app.

Running the same command again is safe. It creates nothing new and keeps the WireGuard
keys and clients, so the QR code stays valid. If you named the first client, pass the same
name again; otherwise a client named `phone` is added. It does:
- resume a run that stopped partway
- update the server to the pushed version of the branch
- re-apply the SSH firewall rule for your current address
- reboot the VM, so the VPN drops for about a minute

What it creates, all in a resource group named `vpn-<region>`:
- a `Standard_B2ats_v2` VM running Ubuntu 24.04, with a static public IP, a 30 GB disk and
  its own virtual network
- a firewall that allows WireGuard (UDP 51820) from anywhere and SSH (TCP 22) only from
  the public IP you ran the script from

The scripts only ever act on resource groups they created and tagged
(`managed-by=vpn-azure-up`); they refuse any other group and never touch a VM outside
those groups. They work in the subscription that is active in `az` when they start, print
its name, and stay on it for the whole run.

Optional environment overrides:

| Variable | Default | Purpose |
|---|---|---|
| `VM_SIZE` | `Standard_B2ats_v2` | VM size |
| `SSH_PUBKEY` | `~/.ssh/id_ed25519.pub` | Public key installed on the VM |
| `SSH_SOURCE` | your current public IPv4 | CIDR allowed to SSH in |
| `ADMIN_USER` | `azureuser` | Admin user on the VM |
| `VPN_REF` | the branch checked out locally | Branch of this repo the VM deploys; it must be pushed |
| `REPO_URL` | this repo on GitHub | Repo the VM clones |
| `IMAGE` | Ubuntu 24.04 LTS | VM image |

### Clients
Run these on the server (`ssh azureuser@<ip>`):
```bash
sudo ~/vpn/vpn-client add laptop      # create a client
sudo ~/vpn/vpn-client qr laptop       # show its QR code
sudo ~/vpn/vpn-client list            # names and tunnel addresses
sudo ~/vpn/vpn-client remove laptop   # revoke it
```
Client configs are kept in `/etc/wireguard/clients/`.

Clients send all traffic through the VPN and use PiHole for DNS. The server carries IPv4
only: IPv6 traffic also goes into the tunnel, where it is dropped, so it cannot leak around
the VPN, and sites that are IPv6-only will not load.

### Admin page and SSH
With the VPN connected, the PiHole admin page is at `http://10.15.20.1:8080/admin` and SSH
works from anywhere as `ssh azureuser@10.15.20.1`. To set the admin password:
```bash
ssh -t azureuser@<ip> "sudo docker exec -it pihole pihole setpassword"
```

### Firewall
Ports 53 and 8080 are not open to the internet, but only the Azure firewall keeps them
closed: on the VM, Docker publishes both on every interface. Do not add a rule that opens
them, or the server becomes a public DNS resolver with a public admin page. To see the
rules in force (there should be exactly two, `wireguard` and `ssh`):
```bash
az network nsg rule list -g vpn-<region> --nsg-name vpn-<region>-nsg -o table
```

### Updating a server
To deploy changes to this repo, push them and run `./azure-up <region>` again. To pull the
latest PiHole image and rebuild dnscrypt-proxy, run the update script on the server:
```bash
ssh azureuser@<ip> '~/vpn/update-server'
```

### Tear down
```bash
./azure-down westus3
```
Lists what is in `vpn-westus3`, asks you to type the group name, then deletes the group
and everything in it. Nothing outside that group is touched. Azure may have created a
group named `NetworkWatcherRG` on its own when the server's network was made; it is free
and is left in place.

### Tests
`./tests/run` runs the script tests. They use fake `az` and `ssh` commands and never
contact Azure or a server.

## WireGuard VPN
`azure-up` sets up WireGuard for you. On a host you set up by hand, run
`./setup-host --endpoint <public-ip>` from a clone of this repo (Ubuntu 24.04). It does not
configure a firewall, so first make sure only UDP 51820 and SSH can reach the host from the
internet (see [Networking](#networking)). Or install [PiVPN](https://pivpn.io) on the same
host:
```bash
curl -L https://install.pivpn.io | bash
```

During setup, set the DNS to the VPN host's tunnel address (e.g. `10.15.20.1`) so all
VPN client traffic routes through PiHole.

## Verify DoH
Visit https://1.1.1.1/help to confirm DNS over HTTPS is working.

## References
- https://github.com/pi-hole/docker-pi-hole
- https://github.com/DNSCrypt/dnscrypt-proxy
- https://developers.cloudflare.com/1.1.1.1/encryption/dns-over-https/
