# PiHole + DNS over HTTPS

## Overview
This sets up PiHole for DNS-level ad/tracker blocking with encrypted upstream DNS via
DNS over HTTPS (DoH) using dnscrypt-proxy. Two containers run via Docker Compose:

1. **dnscrypt-proxy** - Built from source, forwards DNS queries to Cloudflare over HTTPS
2. **PiHole** - Intercepts spam, trackers, and malicious domains

To run it as a VPN server on Azure, one command does everything: see
[Azure quick start](#azure-quick-start).

## Requirements
- Docker and Docker Compose
- Port 53 available on the host (see below)

## Ubuntu: Free up port 53
```bash
sudo nano /etc/systemd/resolved.conf

# Uncomment and set:
DNSStubListener=no

# Save, then keep the host's own DNS working:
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
Both containers run on a private `172.20.0.0/24` bridge network with static IPs. PiHole
publishes ports 53 (TCP/UDP) and 8080 to the host; the admin page is at
`http://<host>:8080/admin`.

On a machine with a public IP address, block ports 53 and 8080 from the internet with a
cloud firewall or router. Docker publishes them on every interface and `ufw` does not
filter them.

Settings in `docker-compose.yaml`:
- `FTLCONF_dns_upstreams` points PiHole at dnscrypt-proxy (`172.20.0.3#5053`). It is pinned
  there and cannot be changed in the admin UI.
- `FTLCONF_dns_listeningMode: 'ALL'` is required in bridge mode. PiHole's default (`LOCAL`)
  would refuse LAN clients, because they are not on the container's own subnet.
- `FTLCONF_webserver_port: '8080'` makes PiHole listen on the published port. A fresh
  PiHole listens on 80.

## Admin password
On first start, PiHole logs a random admin password:
```bash
docker logs pihole 2>&1 | grep -i password
```
That log is lost when the container is recreated (any config change or update). After
that, set a new password:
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
One command builds a VPN server in any Azure region: a VM, a firewall, this PiHole stack
and WireGuard.

You need:
- the [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli), logged in with
  `az login`
- an SSH key at `~/.ssh/id_ed25519.pub` (run `ssh-add` first if it has a passphrase)
- your current branch pushed to GitHub, because the VM clones this repo

```bash
./azure-up westus3      # build the server; ends with a QR code for the WireGuard app
./azure-down westus3    # delete it, after you type the group name to confirm
```

Good to know:
- The region is the short Azure name; `az account list-locations -o table` lists them.
- A run takes several minutes. The first check alone can take a minute or two.
- Everything is created in a resource group named `vpn-<region>`. The scripts refuse to
  touch anything outside groups they created.
- The firewall allows WireGuard (UDP 51820) from anywhere and SSH only from the address
  you ran the script from. Nothing else is open; do not open ports 53 or 8080.
- The first client is named `phone`. To choose a name, add it: `./azure-up westus3 tablet`.
- Running `azure-up` again is safe. It updates the server to what you have pushed, allows
  SSH from your current address, and reboots the VM. Keys and clients are kept. If you
  chose a client name, pass it again.
- Defaults such as the VM size and SSH key can be changed with the environment variables
  listed at the top of `azure-up`.

### On the server
With the VPN connected, the admin page is at `http://10.15.20.1:8080/admin` and SSH is
`ssh azureuser@10.15.20.1`.
```bash
sudo ~/vpn/vpn-client add laptop                  # add a client
sudo ~/vpn/vpn-client qr laptop                   # show its QR code
sudo ~/vpn/vpn-client list                        # list clients
sudo ~/vpn/vpn-client remove laptop               # revoke a client
sudo docker exec -it pihole pihole setpassword    # set the admin password
~/vpn/update-server                               # update PiHole and dnscrypt-proxy
```
The VPN carries IPv4 only. IPv6 is blocked so it cannot leak around the VPN.

### Tests
`./tests/run` uses fake `az` and `ssh` commands and never contacts Azure or a server.

## WireGuard VPN
`azure-up` sets up WireGuard for you. On your own Ubuntu 24.04 host, run
`./setup-host --endpoint <public-ip>` from a clone of this repo. It does not set up a
firewall, so see [Networking](#networking) first.

Or install [PiVPN](https://pivpn.io) and set its DNS to the VPN host's tunnel address
(e.g. `10.15.20.1`) so client traffic goes through PiHole:
```bash
curl -L https://install.pivpn.io | bash
```

## Verify DoH
Visit https://1.1.1.1/help to confirm DNS over HTTPS is working.

## References
- https://github.com/pi-hole/docker-pi-hole
- https://github.com/DNSCrypt/dnscrypt-proxy
- https://developers.cloudflare.com/1.1.1.1/encryption/dns-over-https/
