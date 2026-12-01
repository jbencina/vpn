# Azure VPN Provisioning Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** One command, `./azure-up <region>`, stands up a new WireGuard + Pi-hole + dnscrypt-proxy server in any Azure region and prints a QR code for a phone.

**Architecture:** Two laptop-side bash scripts wrap the Azure CLI: `azure-up` creates a dedicated resource group, firewall and VM, then drives the box over SSH; `azure-down` deletes that one resource group. Two host-side scripts do the on-box work: `setup-host` installs Docker, the existing compose stack and a plain `wg-quick` WireGuard server; `vpn-client` adds, removes and lists clients and shows their QR codes. No PiVPN.

**Tech Stack:** bash, Azure CLI (`az`), OpenSSH, Ubuntu 24.04, Docker Engine + compose plugin, `wireguard-tools`, `qrencode`.

**Spec:** none. The user asked for the plan directly; the decisions a spec would carry are in **Design** below.

## Design

**Why:** a fast, repeatable way to add a VPN exit in a region of the user's choosing. It adds servers; it never replaces or alters existing ones.

**Approaches considered**

| Approach | Trade-off | Verdict |
|---|---|---|
| `az` bash script + SSH-run setup script, plain WireGuard | Live output, re-runnable after a failure, every step readable in the repo | **Chosen** |
| Same, with PiVPN | Third-party interactive installer driven by an options file; its firewall rules depend on install order relative to Docker | Dropped: user said PiVPN is optional, and `wg-quick` is fewer moving parts |
| cloud-init does all on-box setup | One `az` call, but failures hide in `/var/log/cloud-init-output.log` and SSH is still needed for the QR code | Dropped |
| Terraform / Bicep | State files and a second toolchain for one VM | Dropped |

**Decisions (the implementer's fixed inputs)**

- Each region gets its own resource group `vpn-<region>` holding everything the tool creates. VM `vpn-<region>`, NSG `vpn-<region>-nsg`. All tagged `managed-by=vpn-azure-up`.
- VM: `Standard_B2ats_v2`, image `Canonical:ubuntu-24_04-lts:server:latest`, 30 GB `StandardSSD_LRS` OS disk, Standard static public IP, admin user `azureuser`, SSH key auth only.
- Firewall: inbound UDP 51820 from anywhere; inbound TCP 22 from the laptop's current public IPv4 only. Nothing else. Ports 53 and 8080 are never opened; the Pi-hole admin page is reached through the tunnel at `http://10.15.20.1:8080/admin`.
- WireGuard: subnet `10.15.20.0/24`, server `10.15.20.1`, port 51820, client DNS `10.15.20.1` (Pi-hole), client `AllowedIPs = 0.0.0.0/0, ::/0` (the `::/0` blackholes IPv6 so it cannot leak around the IPv4-only tunnel), `PersistentKeepalive = 25`.
- Forwarding rules live in `wg0.conf` `PostUp`/`PostDown`. Docker sets the `FORWARD` policy to `DROP`; inserting accepts when the interface comes up works whichever starts first.
- The host keeps Azure's resolver (stub listener off, `/etc/resolv.conf` linked to `/run/systemd/resolve/resolv.conf`). It does not use Pi-hole for its own lookups, so image builds work while Pi-hole is down.
- A 1 GB swap file, because the VM has 1 GiB RAM and `dnscrypt-proxy` is compiled from source.
- The VM gets the repo by `git clone` of `https://github.com/jbencina/vpn.git` at `VPN_REF` (default `master`). The repo is assumed public, as the readme's clone line implies.
- Each new server gets fresh WireGuard keys and a fresh Pi-hole. Nothing is copied from an existing server.

**Non-goals:** migrating keys or Pi-hole settings from another server; DNS names for the endpoint; IPv6 inside the tunnel; changes to `docker-compose.yaml`.

## Global Constraints

- **Never run the real `az`.** No implementer, reviewer or test may invoke the Azure CLI, not even read-only. Tests put `tests/shims` first on `PATH`. The live run in Task 5 is done by the user.
- `azure-up` may call only these `az` commands: `account show`, `vm list-skus`, `group exists`, `group show`, `group create`, `network nsg create`, `network nsg rule create`, `vm show`, `vm create`. It never stops, deallocates, updates or deletes anything.
- `azure-down` may call only: `group exists`, `group show`, `resource list`, `vm show`, `group delete`. Every `az` call in both scripts that names a resource group names `vpn-<region>` and no other.
- `azure-up`, `azure-down`, `vpn-client` and `tests/run` must run on macOS `/bin/bash` 3.2: no associative arrays, `mapfile`, `${var,,}` or `&>>`. `setup-host` does its real work only on Ubuntu 24.04, but the whole file must parse under bash 3.2 and its argument handling and `--print-wg-conf` must run there, because the tests call them on the laptop.
- Scripts start with `#!/bin/bash` and `set -euo pipefail`, live in the repo root with no extension (like `update-server`), and are committed executable.
- Errors go to stderr as `error: <message>` with exit status 1.
- No new dependencies on the laptop beyond `az`, `ssh`, `curl`, `git`.
- Commit messages end with `Co-Authored-By: Claude Fable 5.2 <noreply@anthropic.com>`.

## Review Focus

1. **A resource group named `vpn-<region>` already exists but was not made by this tool.** Expect: `azure-up` and `azure-down` refuse and make no mutating `az` call. Test in Task 2 and Task 4.
2. **`azure-up` is re-run after a half-finished run.** Expect: it resumes; no second `vm create`, and no `network nsg create` (a second create would reset the rules). The SSH rule is re-applied so a changed laptop IP gets access. Test in Task 3.
3. **The laptop's public IP cannot be detected, or the lookup returns something that is not an IPv4 address.** Expect: abort before any `az` call, telling the user to set `SSH_SOURCE`. Test in Task 2.
4. **A client name WireGuard tooling or the filesystem would choke on** (16+ characters, spaces, leading dash, slash). Expect: rejected on the laptop before a VM exists, and again by `vpn-client`. Tests in Task 1 and Task 2.
5. **The subnet is full, or a client was removed by hand leaving a gap.** Expect: `vpn-client add` reuses the lowest free address, and fails cleanly when `.2`–`.254` are all taken, leaving `wg0.conf` unchanged. Test in Task 1.

## File Structure

| File | Runs on | Responsibility |
|---|---|---|
| `vpn-client` (create) | VM (tested on laptop) | Add or remove a WireGuard client, show its QR code, list clients |
| `setup-host` (create) | VM | Turn a fresh Ubuntu 24.04 box into the VPN server; `--verify` health check |
| `azure-up` (create) | laptop | Create Azure resources, run `setup-host`, reboot, verify, print QR |
| `azure-down` (create) | laptop | Delete one tool-created resource group after confirmation |
| `tests/run` (create) | laptop | Plain-bash test runner; `bash -n` on all scripts; `shellcheck` when installed |
| `tests/shims/{az,ssh,curl,wg,wg-quick,qrencode,ssh-keygen}` (create) | laptop | Fakes that log their arguments and return canned output |
| `readme.md` (modify) | — | Document the Azure quick start |

---

### Task 1: `vpn-client` and the test harness

**Files:**
- Create: `vpn-client`, `tests/run`, `tests/shims/wg`, `tests/shims/wg-quick`, `tests/shims/qrencode`

**Interfaces:**
- Produces:
  - `vpn-client add <name>` — creates `$WG_DIR/clients/<name>.conf` (mode 600), appends a peer to `$WG_DIR/wg0.conf`, then runs `wg syncconf wg0 <(wg-quick strip wg0)` unless `VPN_CLIENT_NO_RELOAD=1`.
  - `vpn-client qr <name>` — runs `qrencode -t ansiutf8 < $WG_DIR/clients/<name>.conf`.
  - `vpn-client list` — one line per client: `<name> <ip>`.
  - `vpn-client remove <name>` — deletes that client's peer block from `$WG_DIR/wg0.conf` (the `# client: <name>` line through its `AllowedIPs` line, plus the blank line before it), deletes `$WG_DIR/clients/<name>.conf`, then reloads exactly as `add` does. The removed client can no longer connect once the reload runs.
  - `WG_DIR` defaults to `/etc/wireguard`. Reads `$WG_DIR/wg0.conf` (`Address`, `ListenPort`), `$WG_DIR/server.pub`, `$WG_DIR/endpoint` (one line: IP or hostname). Task 2 writes those three files.
  - Client name rule, reused by Task 3: `^[a-zA-Z0-9][a-zA-Z0-9_-]{0,14}$`.
  - Peer block appended to `wg0.conf`, exactly:
    ```
    
    # client: <name>
    [Peer]
    PublicKey = <client public key>
    PresharedKey = <psk>
    AllowedIPs = <prefix>.<n>/32
    ```
  - Client config, exactly:
    ```
    [Interface]
    PrivateKey = <client private key>
    Address = <prefix>.<n>/32
    DNS = <prefix>.1
    
    [Peer]
    PublicKey = <contents of server.pub>
    PresharedKey = <psk>
    Endpoint = <contents of endpoint>:<ListenPort>
    AllowedIPs = 0.0.0.0/0, ::/0
    PersistentKeepalive = 25
    ```
  - `tests/run`: exits 0 only if every test passes. Helpers `assert_eq <expected> <actual> <label>`, `assert_contains <haystack> <needle> <label>`, `assert_fails <label> <cmd...>`. It prepends `tests/shims` to `PATH`, gives each test a fresh `mktemp -d` as `WG_DIR`, and prints `PASS`/`FAIL` per test plus a final count. Later tasks add test functions to this file.

- [ ] **Step 1: Write the shims**

`tests/shims/wg`: `genkey` prints `PRIV$RANDOM`; `pubkey` reads stdin and prints `PUB-<stdin>`; `genpsk` prints `PSK$RANDOM`; anything else appends its arguments to `$SHIM_LOG` and exits 0. `tests/shims/wg-quick`: appends `wg-quick <args>` to `$SHIM_LOG` and exits 0. `tests/shims/qrencode`: appends `qrencode <args>` and its stdin to `$SHIM_LOG`.

- [ ] **Step 2: Write `tests/run` with the failing `vpn-client` tests**

A fixture function writes `wg0.conf` (`Address = 10.15.20.1/24`, `ListenPort = 51820`), `server.pub` (`SERVERPUB`) and `endpoint` (`203.0.113.7`). All tests set `VPN_CLIENT_NO_RELOAD=1` except `test_add_reloads`.

```
test_add_first_client      add phone -> clients/phone.conf contains "Address = 10.15.20.2/32",
                           "DNS = 10.15.20.1", "PublicKey = SERVERPUB",
                           "Endpoint = 203.0.113.7:51820", "AllowedIPs = 0.0.0.0/0, ::/0",
                           "PersistentKeepalive = 25"; wg0.conf contains "# client: phone"
                           and "AllowedIPs = 10.15.20.2/32"; file mode is 600
test_add_second_client     add phone; add laptop -> laptop.conf has "Address = 10.15.20.3/32"
test_add_reuses_gap        wg0.conf pre-seeded with peers at .2 and .4 -> add x gets 10.15.20.3
test_add_duplicate         add phone twice -> second exits 1, wg0.conf byte-identical to before
test_add_bad_names         each of "", "-x", "a b", "a/b", "abcdefghijklmnop" (16 chars),
                           "../x" -> exits 1, no file created under clients/
test_add_subnet_full       wg0.conf pre-seeded with peers .2 through .254 -> exits 1,
                           wg0.conf unchanged, stderr contains "no free address"
test_add_reloads           without VPN_CLIENT_NO_RELOAD -> $SHIM_LOG contains "syncconf wg0"
test_qr                    add phone; qr phone -> $SHIM_LOG contains "qrencode -t ansiutf8"
                           and the phone private key line
test_qr_unknown            qr nobody -> exits 1, stderr contains "no such client"
test_list                  add phone; add laptop -> output is exactly
                           "phone 10.15.20.2\nlaptop 10.15.20.3"
test_remove                add phone; add laptop; remove phone -> exits 0; clients/phone.conf
                           is gone; wg0.conf has no "# client: phone" and no
                           "AllowedIPs = 10.15.20.2/32"; the laptop block and the
                           [Interface] section are byte-identical to before the removal;
                           list prints exactly "laptop 10.15.20.3"
test_remove_similar_name   add phone; add phone2; remove phone -> "# client: phone2" and
                           clients/phone2.conf remain
test_remove_unknown        remove nobody -> exits 1, stderr contains "no such client",
                           wg0.conf unchanged
test_remove_then_add       add phone; add laptop; remove phone; add tablet -> tablet gets
                           10.15.20.2
test_remove_reloads        without VPN_CLIENT_NO_RELOAD -> $SHIM_LOG contains "syncconf wg0"
                           after the remove
test_syntax                bash -n succeeds for every script that exists among
                           vpn-client setup-host azure-up azure-down; if shellcheck is on
                           PATH, it also passes for each
```

- [ ] **Step 3: Run the tests and confirm they fail**

Run: `./tests/run`
Expected: every `vpn-client` test reports `FAIL` (script missing); exit status 1.

- [ ] **Step 4: Implement `vpn-client`**

Derive `<prefix>` from the first three octets of the `Address` line and the port from `ListenPort`. Pick the lowest `n` in 2–254 for which `AllowedIPs = <prefix>.<n>/32` is absent from `wg0.conf`. Validate the name and check for a duplicate before generating keys or writing anything. Create `clients/` with mode 700 and write files under `umask 077`. For `remove`, match the marker line exactly (`# client: <name>` and nothing after it) so `phone` never matches `phone2`, and rewrite `wg0.conf` through a temp file in `$WG_DIR` moved into place, keeping mode 600.

- [ ] **Step 5: Run the tests and confirm they pass**

Run: `./tests/run`
Expected: all tests `PASS`; exit status 0.

- [ ] **Step 6: Commit**

```bash
git add vpn-client tests/
git commit -m "Add vpn-client for WireGuard client configs, with test harness"
```

---

### Task 2: `azure-up` preflight (validation and safety guards)

**Files:**
- Create: `azure-up`, `tests/shims/az`, `tests/shims/curl`
- Modify: `tests/run`

**Interfaces:**
- Consumes: the client name rule from Task 1.
- Produces:
  - Usage: `azure-up <region> [client-name]`; `client-name` defaults to `phone`.
  - Environment overrides and defaults: `VM_SIZE=Standard_B2ats_v2`, `SSH_PUBKEY=$HOME/.ssh/id_ed25519.pub`, `SSH_SOURCE` (default: detected), `ADMIN_USER=azureuser`, `VPN_REF=master`, `REPO_URL=https://github.com/jbencina/vpn.git`, `IMAGE=Canonical:ubuntu-24_04-lts:server:latest`, `REBOOT_WAIT=20`, `SSH_WAIT_TRIES=60`.
  - Names used by Task 3 and Task 4: `RG=vpn-$region`, `VM=vpn-$region`, `NSG=vpn-$region-nsg`, `TAG=managed-by=vpn-azure-up`.
  - Shell function `preflight` that runs the checks below in order and returns only if all pass. Task 3 calls its work after `preflight`.
  - `tests/shims/az`: appends one line `az <args>` to `$SHIM_LOG`, then answers from environment variables set by the test: `AZ_LOGGED_IN` (default `1`; `0` makes `account show` exit 1), `AZ_SKU_OUT` (stdout of `vm list-skus`; default `Standard_B2ats_v2` followed by a tab), `AZ_GROUP_EXISTS` (`true`/`false`, default `false`), `AZ_GROUP_TAG` (stdout of `group show`, default `vpn-azure-up`), `AZ_VM_EXISTS` (default `0`; `0` makes `vm show` without `-d` exit 3), `AZ_PUBLIC_IP` (stdout of `vm show -d`, default `203.0.113.7`). Everything else exits 0 silently.
  - `tests/shims/curl`: prints `$CURL_OUT` (default `198.51.100.4`) and exits `$CURL_RC` (default `0`).

**Preflight checks, in order**

1. Arguments: region matches `^[a-z0-9]+$`; client name matches the Task 1 rule; `$SSH_PUBKEY` is a readable file. Wrong argument count prints usage to stderr.
2. SSH source: if `SSH_SOURCE` is unset, run `curl -4 -fsS --max-time 10 https://api.ipify.org`; the result must match `^[0-9]{1,3}(\.[0-9]{1,3}){3}$` and becomes `<ip>/32`. On failure: `error: could not detect your public IPv4; set SSH_SOURCE=<cidr>`. An explicit `SSH_SOURCE` is used as given and `curl` is not called.
3. Login: `az account show --query name -o tsv`. On failure: `error: not logged in to Azure; run: az login`. On success print `Subscription: <name>`.
4. Size offered in region:
   ```bash
   az vm list-skus --location "$region" --size "$VM_SIZE" --resource-type virtualMachines \
     --query "[?name=='$VM_SIZE'] | [0] | [name, join(',', restrictions[].reasonCode)]" -o tsv
   ```
   Empty output: `error: $VM_SIZE is not offered in '$region' (or the region name is wrong)`. A non-empty second tab-separated field: `error: $VM_SIZE is restricted in '$region' for this subscription: <field>`.
5. Resource group guard: `az group exists -n "$RG"`. If `true`, `az group show -n "$RG" --query 'tags."managed-by"' -o tsv` must print `vpn-azure-up`; otherwise `error: resource group '$RG' exists and was not created by azure-up; refusing to touch it`. If `false`, nothing is created yet (Task 3 creates it).

- [ ] **Step 1: Write the shims and the failing tests**

Each test runs `azure-up` with a temp pubkey file in `SSH_PUBKEY`, `REBOOT_WAIT=0` and a fresh `$SHIM_LOG`. "No mutation" means `$SHIM_LOG` has no line matching `az (group create|network|vm create)`.

```
test_up_usage               no args -> exits 1, stderr contains "usage: azure-up"
test_up_bad_region          "West US" and "west-us;rm" -> exits 1, $SHIM_LOG empty
test_up_bad_client          westus3 with each bad name from test_add_bad_names except ""
                            -> exits 1, $SHIM_LOG empty
test_up_missing_pubkey      SSH_PUBKEY=/nonexistent -> exits 1, $SHIM_LOG empty
test_up_ip_detect_fails     CURL_RC=7 -> exits 1, stderr contains "set SSH_SOURCE", no az line
test_up_ip_detect_garbage   CURL_OUT="<html>" and CURL_OUT="2001:db8::1" -> same as above
test_up_ssh_source_given    SSH_SOURCE=10.0.0.0/8 -> ssh rule call (Task 3) carries
                            10.0.0.0/8; write the assertion now, it passes after Task 3
test_up_not_logged_in       AZ_LOGGED_IN=0 -> exits 1, stderr contains "az login", no mutation
test_up_sku_absent          AZ_SKU_OUT="" -> exits 1, stderr contains "not offered", no mutation
test_up_sku_restricted      AZ_SKU_OUT=$'Standard_B2ats_v2\tNotAvailableForSubscription'
                            -> exits 1, stderr contains "restricted", no mutation
test_up_foreign_group       AZ_GROUP_EXISTS=true AZ_GROUP_TAG="" -> exits 1, stderr contains
                            "refusing to touch it", no mutation
```

- [ ] **Step 2: Run the tests and confirm they fail**

Run: `./tests/run`
Expected: the new `test_up_*` tests `FAIL`; Task 1 tests still `PASS`.

- [ ] **Step 3: Implement `azure-up` through `preflight`**

After `preflight` returns, the script ends with a placeholder call to a `provision` function that Task 3 defines; for now `provision` is `:`.

- [ ] **Step 4: Run the tests and confirm they pass**

Run: `./tests/run`
Expected: all pass except `test_up_ssh_source_given`, which passes after Task 3.

- [ ] **Step 5: Commit**

```bash
git add azure-up tests/
git commit -m "Add azure-up preflight checks and resource group guard"
```

---

### Task 3: `azure-up` provisioning and SSH orchestration

**Files:**
- Modify: `azure-up`, `tests/run`
- Create: `tests/shims/ssh`

**Interfaces:**
- Consumes: `preflight`, names and env defaults from Task 2; `setup-host` command line from Task 5 (`~/vpn/setup-host --endpoint <ip> --client <name>` and `~/vpn/setup-host --verify`); `vpn-client qr <name>` from Task 1.
- Produces: `provision`, run after `preflight`. `tests/shims/ssh` appends `ssh <args>` to `$SHIM_LOG` and exits 0.

**`provision`, in order**

1. If the group does not exist: `az group create -n "$RG" -l "$region" --tags "$TAG"`.
2. `az vm show -g "$RG" -n "$VM"` decides whether the VM exists. Only when it does not:
   ```bash
   az network nsg create -g "$RG" -n "$NSG" -l "$region" --tags "$TAG"
   az network nsg rule create -g "$RG" --nsg-name "$NSG" -n wireguard --priority 100 \
     --direction Inbound --access Allow --protocol Udp \
     --source-address-prefixes '*' --destination-port-ranges 51820
   ```
3. Always (create or re-apply):
   ```bash
   az network nsg rule create -g "$RG" --nsg-name "$NSG" -n ssh --priority 110 \
     --direction Inbound --access Allow --protocol Tcp \
     --source-address-prefixes "$SSH_SOURCE" --destination-port-ranges 22
   ```
4. Only when the VM does not exist:
   ```bash
   az vm create -g "$RG" -n "$VM" -l "$region" --image "$IMAGE" --size "$VM_SIZE" \
     --admin-username "$ADMIN_USER" --authentication-type ssh --ssh-key-values "$SSH_PUBKEY" \
     --nsg "$NSG" --public-ip-sku Standard --public-ip-address-allocation static \
     --storage-sku StandardSSD_LRS --os-disk-size-gb 30 --tags "$TAG"
   ```
5. `ip=$(az vm show -d -g "$RG" -n "$VM" --query publicIps -o tsv)`; abort if empty.
6. `wait_for_ssh`: up to `$SSH_WAIT_TRIES` attempts, 5 s apart, of `ssh $SSH_OPTS "$ADMIN_USER@$ip" true`, where `SSH_OPTS="-o StrictHostKeyChecking=accept-new -o ConnectTimeout=5 -o BatchMode=yes"`. On exhaustion: `error: SSH to $ip did not come up`.
7. Remote setup, one SSH command:
   ```bash
   cloud-init status --wait >/dev/null 2>&1 || true
   command -v git >/dev/null || sudo apt-get install -y git
   if [ -d ~/vpn/.git ]; then git -C ~/vpn pull --ff-only
   else git clone --branch "<VPN_REF>" "<REPO_URL>" ~/vpn; fi
   ~/vpn/setup-host --endpoint "<ip>" --client "<client>"
   ```
8. Reboot and verify: `ssh ... 'sudo systemctl reboot' || true`; `sleep "$REBOOT_WAIT"`; `wait_for_ssh`; `ssh ... '~/vpn/setup-host --verify'`. A failed verify aborts with the remote output shown.
9. `ssh ... "sudo ~/vpn/vpn-client qr <client>"`, then print:
   ```
   VPN is up in <region>.
     Endpoint:      <ip>:51820
     SSH:           ssh azureuser@<ip>   (allowed from <SSH_SOURCE>; from elsewhere, connect the VPN and use 10.15.20.1)
     Pi-hole admin: http://10.15.20.1:8080/admin   (through the tunnel)
     Admin password: ssh azureuser@<ip> "sudo docker logs pihole 2>&1 | grep -i password"
     More clients:  ssh azureuser@<ip> "sudo ~/vpn/vpn-client add <name> && sudo ~/vpn/vpn-client qr <name>"
     Remove client: ssh azureuser@<ip> "sudo ~/vpn/vpn-client remove <name>"
     Tear down:     ./azure-down <region>
   ```

- [ ] **Step 1: Write the ssh shim and the failing tests**

```
test_up_fresh_run        westus3 -> $SHIM_LOG contains, in this order: "az group create -n
                         vpn-westus3 -l westus3", "az network nsg create", the wireguard rule
                         (Udp, 51820), the ssh rule (Tcp, 22, 198.51.100.4/32), "az vm create";
                         then ssh lines containing "setup-host --endpoint 203.0.113.7 --client
                         phone", "systemctl reboot", "setup-host --verify", "vpn-client qr phone"
test_up_vm_create_args   the "az vm create" line contains each of: "--size Standard_B2ats_v2",
                         "--image Canonical:ubuntu-24_04-lts:server:latest",
                         "--authentication-type ssh", "--nsg vpn-westus3-nsg",
                         "--storage-sku StandardSSD_LRS", "--tags managed-by=vpn-azure-up"
test_up_only_two_rules   exactly two "az network nsg rule create" lines; none contains
                         "53" or "8080" as a destination port
test_up_allowlist        every "az" line in $SHIM_LOG starts with one of the nine allowed
                         commands in Global Constraints; none contains "delete", "stop",
                         "deallocate", "restart" or "update"
test_up_only_own_group   every -g / -n group argument in $SHIM_LOG is vpn-westus3 (or
                         vpn-westus3-nsg for --nsg-name / nsg -n)
test_up_resume           AZ_GROUP_EXISTS=true AZ_VM_EXISTS=1 -> no "az group create", no
                         "az network nsg create", no "az vm create"; exactly one rule create
                         (ssh); ssh lines as in test_up_fresh_run
test_up_custom_client    westus3 tablet -> ssh lines contain "--client tablet" and
                         "vpn-client qr tablet"
test_up_no_public_ip     AZ_PUBLIC_IP="" -> exits 1 before any ssh line
```

- [ ] **Step 2: Run the tests and confirm they fail**

Run: `./tests/run`
Expected: the new tests `FAIL`.

- [ ] **Step 3: Implement `provision`, `wait_for_ssh` and the summary**

- [ ] **Step 4: Run the tests and confirm they pass**

Run: `./tests/run`
Expected: all tests `PASS`, including `test_up_ssh_source_given`.

- [ ] **Step 5: Commit**

```bash
git add azure-up tests/
git commit -m "Add azure-up provisioning and remote setup"
```

---

### Task 4: `azure-down`

**Files:**
- Create: `azure-down`, `tests/shims/ssh-keygen`
- Modify: `tests/run`

**Interfaces:**
- Consumes: `RG`, `VM` naming and the tag from Task 2; the `az` shim.
- Produces: `azure-down <region>`.

**Behavior, in order**

1. Region validated as in Task 2.
2. `az group exists -n "$RG"`; `false` → `error: no resource group '$RG'`.
3. Tag check identical to Task 2's guard; mismatch → `error: resource group '$RG' was not created by azure-up; refusing to delete it`.
4. Fetch the IP with `az vm show -d ...` (best effort, may be empty).
5. Print `az resource list -g "$RG" -o table`, then prompt `Type '<RG>' to delete everything above: ` and read one line from stdin. Anything else → `Aborted.` and exit 1, with no delete.
6. `az group delete -n "$RG" --yes`.
7. If an IP was found: `ssh-keygen -R "$ip" >/dev/null 2>&1 || true`.

- [ ] **Step 1: Write the failing tests**

```
test_down_confirmed       AZ_GROUP_EXISTS=true, stdin "vpn-westus3" -> $SHIM_LOG contains
                          "az group delete -n vpn-westus3 --yes" and "ssh-keygen -R 203.0.113.7"
test_down_wrong_answer    stdin "yes" and stdin "" -> exits 1, no "group delete" line
test_down_foreign_group   AZ_GROUP_EXISTS=true AZ_GROUP_TAG="" -> exits 1, stderr contains
                          "refusing to delete it", no "group delete" and no "resource list"
test_down_missing_group   AZ_GROUP_EXISTS=false -> exits 1, no "group delete"
test_down_allowlist       every "az" line starts with one of the five allowed commands; the
                          only line containing "delete" is the group delete of vpn-westus3
```

- [ ] **Step 2: Run the tests and confirm they fail**

Run: `./tests/run`
Expected: the new tests `FAIL`.

- [ ] **Step 3: Implement `azure-down`**

- [ ] **Step 4: Run the tests and confirm they pass**

Run: `./tests/run`
Expected: all tests `PASS`.

- [ ] **Step 5: Commit**

```bash
git add azure-down tests/
git commit -m "Add azure-down to remove a tool-created VPN resource group"
```

---

### Task 5: `setup-host`

This script cannot run on the laptop. Its one pure piece (`wg0.conf` rendering) is tested locally; the rest is proven by the user's live run in Task 6.

**Files:**
- Create: `setup-host`
- Modify: `tests/run`

**Interfaces:**
- Consumes: `vpn-client add <name>` and the `$WG_DIR` layout from Task 1.
- Produces:
  - `setup-host --endpoint <ip-or-host> [--client <name>]` — full setup; `--client` defaults to `phone`. Run as a sudo-capable non-root user from inside the repo clone. Safe to re-run: every step is skipped when already done.
  - `setup-host --verify` — prints one `PASS`/`FAIL`/`WARN` line per check; exits 1 if any `FAIL`.
  - `setup-host --print-wg-conf <private-key> <egress-iface>` — prints the server config to stdout and does nothing else (the testable seam).

**Server config printed by `--print-wg-conf`, exactly**

```
[Interface]
Address = 10.15.20.1/24
ListenPort = 51820
PrivateKey = <private-key>
PostUp = iptables -I FORWARD 1 -i %i -j ACCEPT; iptables -I FORWARD 1 -o %i -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT; iptables -t nat -A POSTROUTING -s 10.15.20.0/24 -o <egress-iface> -j MASQUERADE
PostDown = iptables -D FORWARD -i %i -j ACCEPT; iptables -D FORWARD -o %i -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT; iptables -t nat -D POSTROUTING -s 10.15.20.0/24 -o <egress-iface> -j MASQUERADE
```

**Setup steps, in order** (all `apt-get` calls use `DEBIAN_FRONTEND=noninteractive` and `-o DPkg::Lock::Timeout=300`)

1. Refuse to run as root, or without `--endpoint`.
2. Packages: `apt-get update`, then install `ca-certificates curl git iptables wireguard-tools qrencode dnsutils`.
3. Swap, only if `swapon --show` prints nothing: 1 GB `/swapfile`, mode 600, `mkswap`, `swapon`, and an `/etc/fstab` line.
4. Free port 53: write `/etc/systemd/resolved.conf.d/10-no-stub.conf` containing `[Resolve]` and `DNSStubListener=no`; `ln -sf /run/systemd/resolve/resolv.conf /etc/resolv.conf`; `systemctl restart systemd-resolved`; then `getent hosts github.com` must succeed or the script aborts.
5. Docker, only if `docker` is missing: `curl -fsSL https://get.docker.com | sudo sh`; add the user to the `docker` group.
6. Stack: `sudo docker compose up -d --build` in the repo directory, then poll up to 180 s for `sudo docker exec pihole dig +short +time=2 +tries=1 @127.0.0.1 example.com` to print an address.
7. WireGuard server, only if `/etc/wireguard/wg0.conf` is missing: under `umask 077`, generate the key pair, write `wg0.conf` from `--print-wg-conf` using the default-route interface (`ip -o -4 route show to default`, field 5), write `server.pub`, and write `net.ipv4.ip_forward=1` to `/etc/sysctl.d/99-wireguard.conf` and apply it.
8. Write `/etc/wireguard/endpoint` with the `--endpoint` value (every run, so a re-run can correct it).
9. `systemctl enable --now wg-quick@wg0`.
10. Client, only if `/etc/wireguard/clients/<name>.conf` is missing: `sudo ./vpn-client add <name>`.
11. Run the `--verify` checks.

**`--verify` checks**

| Check | Command | On failure |
|---|---|---|
| Docker running | `systemctl is-active --quiet docker` | FAIL |
| Both containers running | `docker inspect -f '{{.State.Running}}'` for `pihole` and `dnscrypt-proxy` | FAIL |
| WireGuard up | `systemctl is-active --quiet wg-quick@wg0` and `wg show wg0` | FAIL |
| IP forwarding | `sysctl -n net.ipv4.ip_forward` is `1` | FAIL |
| Forward rule present | `iptables -S FORWARD` has an `-i wg0 ... -j ACCEPT` line | FAIL |
| NAT rule present | `iptables -t nat -S POSTROUTING` has a `10.15.20.0/24 ... MASQUERADE` line | FAIL |
| DNS on the tunnel address | `dig +short +time=3 +tries=2 @10.15.20.1 example.com` prints an address | FAIL |
| Pi-hole admin page | `curl -fsS -o /dev/null --max-time 5 http://127.0.0.1:8080/admin/` | WARN: `Pi-hole admin not answering on 8080; a fresh Pi-hole may listen on 80 unless FTLCONF_webserver_port is set in docker-compose.yaml` |

The last check is a warning because the compose file maps `8080:8080` without setting the web port, and the default port of a fresh Pi-hole v6 container could not be confirmed from its docs. Changing `docker-compose.yaml` is out of scope: it would also change the user's existing server.

- [ ] **Step 1: Write the failing tests**

```
test_setup_print_wg_conf   --print-wg-conf KEY123 eth0 -> output equals the block above with
                           KEY123 and eth0 substituted (compare whole output)
test_setup_requires_endpoint   no arguments -> exits 1, stderr contains "--endpoint"
```

- [ ] **Step 2: Run the tests and confirm they fail**

Run: `./tests/run`
Expected: the two new tests `FAIL`.

- [ ] **Step 3: Implement `setup-host`**

Argument parsing and `--print-wg-conf` must not touch the system, so the two tests run on macOS. Everything else may assume Ubuntu 24.04.

- [ ] **Step 4: Run the tests and confirm they pass**

Run: `./tests/run`
Expected: all tests `PASS`; `test_syntax` now covers all four scripts.

- [ ] **Step 5: Commit**

```bash
git add setup-host tests/
git commit -m "Add setup-host for Docker stack and WireGuard server setup"
```

---

### Task 6: Readme and the live run

**Files:**
- Modify: `readme.md`

- [ ] **Step 1: Add an "Azure quick start" section to `readme.md`, above "WireGuard VPN"**

Cover, in this order: prerequisites (`az login` done, an SSH key at `~/.ssh/id_ed25519.pub`); `./azure-up <region> [client-name]` and what it creates (resource group `vpn-<region>`, the two firewall rules); the environment overrides from Task 2; adding, listing and removing clients with `vpn-client`; reaching the Pi-hole admin page through the tunnel; `./azure-down <region>`; and one sentence stating that the scripts only ever act on resource groups they created and tagged. In the existing "WireGuard VPN" section, add one line saying PiVPN remains the manual route for non-Azure hosts.

- [ ] **Step 2: Run the full suite**

Run: `./tests/run`
Expected: all tests `PASS`; exit status 0.

- [ ] **Step 3: Commit**

```bash
git add readme.md
git commit -m "Document Azure quick start"
```

- [ ] **Step 4: Hand the live run to the user (do not run it yourself)**

Give the user this checklist. The implementer stops here.

1. Push the branch, then: `VPN_REF=azure-provision ./azure-up <region>`
2. Expect: the preflight lines, resource creation, the setup log, a reboot, every `--verify` line `PASS`, then a QR code.
3. Scan the QR code in the WireGuard phone app and connect. `https://1.1.1.1/help` should show DNS over HTTPS in use; `http://10.15.20.1:8080/admin` should load (if `--verify` warned about 8080, report that).
4. Run `./azure-up <region>` a second time. Expect: it resumes, creates nothing, and ends with the same QR code.
5. `./azure-down <region>`, typing the group name to confirm. Expect: the group is deleted and no other resource group changes.
