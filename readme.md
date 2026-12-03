# WireGuard VPN + PiHole + DNS over HTTPS

## Overview
A self-hosted VPN server that blocks ads and trackers and encrypts its DNS lookups. It
has three parts:

1. **WireGuard** - Runs on the host and carries client traffic
2. **PiHole** - Container that intercepts spam, trackers, and malicious domains
3. **dnscrypt-proxy** - Container built from source that forwards DNS queries to
   Cloudflare over HTTPS (DoH)

There are three ways to run it:
- **On Azure**: one command builds everything. See [Azure quick start](#azure-quick-start).
- **On your own Ubuntu 26.04 host**: one script installs everything. See
  [Your own host](#your-own-host).
- **DNS only, without the VPN** (for example as a home network's DNS server): follow the
  manual steps in [Requirements](#requirements) through [Setup](#setup).

## Requirements
These manual steps are for the DNS-only install. `azure-up` and `setup-host` do them for
you.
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
filter them. `setup-host` (and so `azure-up`) also blocks both ports on the host's public
network interface, as a second layer; the manual DNS-only install does not.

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
./azure-client add westus3 laptop        # add a computer: saves laptop.conf to import in the app
./azure-client add westus3 tablet --qr   # add another phone or tablet: shows a QR code
./azure-client list westus3              # list devices
./azure-client remove westus3 laptop     # revoke a device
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
- After the QR code, `azure-up` offers to delete the client's key from the server. Say
  `yes` once the app shows the tunnel: the server only keeps the key to show the QR code,
  and the phone keeps working without it.
- Running `azure-up` again is safe. It updates the server to what you have pushed, allows
  SSH from your current address, and reboots the VM. Keys and clients are kept. If you
  chose a client name, pass it again.
- The server updates itself. `azure-up` installs every pending update. After that,
  security updates install daily, and it reboots at 09:30 UTC when one needs it, which
  drops the VPN for a minute. PiHole and dnscrypt-proxy update on Sundays at about
  10:30 UTC. `REBOOT_TIME` and `UPDATE_CALENDAR` at the top of `setup-host` change the
  times.
- Defaults such as the VM size and SSH key can be changed with the environment variables
  listed at the top of `azure-up`.

### On the server
With the VPN connected, the admin page is at `http://10.15.20.1:8080/admin` and SSH is
`ssh azureuser@10.15.20.1`.
```bash
sudo ~/vpn/vpn-client add tablet                  # add a client
sudo ~/vpn/vpn-client qr tablet                   # show its QR code (phones and tablets)
sudo ~/vpn/vpn-client show tablet                 # print its config as text (computers)
sudo ~/vpn/vpn-client forget tablet               # once it connects: delete its key from the server
sudo ~/vpn/vpn-client list                        # list clients
sudo ~/vpn/vpn-client remove tablet               # revoke a client
sudo docker exec -it pihole pihole setpassword    # set the admin password
~/vpn/update-server                               # update PiHole and dnscrypt-proxy now
```
A client whose key was deleted keeps working, but its QR code and config cannot be shown
again. If you lose the device's config, remove the client and add it again.

### Managing devices
`azure-client` adds, lists and removes devices from any machine that has this repo and is
logged in to Azure. Each command takes a few seconds and does not rebuild or reboot the
server.

A computer cannot scan a QR code, so it imports a file instead:
```bash
./azure-client add westus3 laptop
```
This saves
`laptop.conf` in the current directory and deletes the key from the server, so the file
is the only copy. Load it, then delete it:
- **macOS and Windows**: in the [WireGuard app](https://www.wireguard.com/install/), choose
  "Import tunnel(s) from file".
- **Linux**: `sudo install -m 600 laptop.conf /etc/wireguard/vpn.conf`, then
  `sudo wg-quick up vpn`.

For another phone or tablet, add `--qr` to get a QR code instead of a file.

Each device needs its own name. Two devices sharing one config knock each other offline.

`./azure-client list westus3` shows every device and its tunnel address.
`./azure-client remove westus3 laptop` revokes one: it is cut off at once, without a
confirmation prompt, and needs `add` again to come back.

The VPN carries IPv4 only. IPv6 is blocked so it cannot leak around the VPN.

### Tests
`./tests/run` replaces every outside command (`az`, `ssh`, `git`, `curl`, `wg` and the
rest) with a fake from `tests/shims`, so it never contacts Azure or a server.

## Your own host
On an Ubuntu 26.04 host with a public address, run this from a clone of this repo, as a
normal user who can sudo:
```bash
./setup-host --endpoint <public-ip-or-hostname>
```
It installs Docker, starts PiHole and dnscrypt-proxy, and sets up WireGuard with a first
client named `phone` (add `--client <name>` to choose another name). Show that client's
QR code with `sudo ./vpn-client qr phone`. The commands under
[On the server](#on-the-server) work here too, from wherever you cloned the repo.

It blocks ports 53 and 8080 on the public network interface and turns on the automatic
updates described above. It does not set up any other firewall: allow UDP 51820 in for
WireGuard, and see [Networking](#networking). Because of that block, do not use it for a
DNS server that LAN clients reach directly; follow the manual steps instead.

## Verify DoH
Visit https://1.1.1.1/help to confirm DNS over HTTPS is working.

## References
- https://github.com/pi-hole/docker-pi-hole
- https://github.com/DNSCrypt/dnscrypt-proxy
- https://developers.cloudflare.com/1.1.1.1/encryption/dns-over-https/
