# Environmental Integrity & System Impact Report

The MSL Setup is architected with a **"Non-Destructive First"** philosophy. Every modification is scoped, audited, and fully reversible. This document outlines the precise boundaries of MSL's operations and our commitment to preserving your existing Proxmox VE configuration.

**"Non-Destructive First"** philosophy is depicted as below.
<img width="1019" height="527" alt="non destructive first" src="https://github.com/user-attachments/assets/ea4fe7d6-10e6-463a-a552-8c15cf6fab8c" />

## Execution Flow

```
00_configNetwork.sh           # TUI: detect existing networks, generate .env, network diagram (SVG)

01_networkSetup.sh            # Phase 1 (always restores first, then rebuilds)
├─ 0103_clusterSetup.sh --restore   # Remove the previous cluster setup (if any)
├─ 0102_setupNetwork.sh             # SDN / IPSets / Datacenter firewall rules / gateway hooks + backup/restore
└─ 0103_clusterSetup.sh             # Cluster only: mslcm enable-cluster / add-node (keepalived, VXLAN peers)

02_vpnSetup.sh                # Phase 2
├─ 0201_createPritunlVM.sh          # AlmaLinux cloud-init VM create/destroy + validation
└─ 0202_configurePritunl.sh         # Pritunl / MongoDB setup + per-project servers and organizations

0301_setupSelfCarePortal.sh   # Corporate edition only: Proxmox RBAC self-care (pools/groups/users/ACL)

99_uninstall.sh               # 0301 --restore → 0201 --destroy → 0103 --restore → 0102 --restore → remove diagram
```

## Key Points (Read First)

- **Backup, then restore before every rebuild**
  - On the first run, `0102_setupNetwork.sh` backs up the Datacenter / host firewall options as they were before MSL Setup, and the settings (`.env`) used for the install (`sdn_backup/`).
  - Every later run of `01_networkSetup.sh`, `01_networkSetup.sh --restore`, and `99_uninstall.sh` first restores that state, then (except for restore / uninstall) builds everything again. It is not a differential update.
  - After a successful restore / uninstall the backup is deleted, and the next run takes a new one.

- **The restore removes MSL Setup's own SDN objects and resets the firewall options**
  - The restore deletes the SDN objects that MSL Setup creates, identified by name: zones `vpndmz` / `devpjNN`, VNets `vpndmzvn` / `vnetpjNN` and their subnets, and IPSets `devpjs` / `mainlan` / `vpn_guest_pool` / `all_private_ip` / `vxlan_peers` (`vxlan_peers` is removed when the cluster mode is disabled). They are removed with the settings saved at install, so editing `.env` afterwards does not change what is removed.
  - Zones, VNets, subnets and IPSets with other names, including ones you created after installing MSL Setup, are kept. Do not use the names above for your own objects.
  - The Datacenter / host firewall options are set back to the backed-up values. If you change them while MSL Setup is installed, set them again after a re-run or restore.

- **Firewall rules are identified by their comment**
  - Datacenter firewall rules whose comment starts with `MSLSetup` belong to MSL Setup and are deleted on re-run, restore and uninstall. Do not edit these comments, and do not use `MSLSetup` comments for your own rules.

- **Reserved names**
  - MSL Setup uses the SDN zone names `vpndmz` and `devpjXX`, the VNet names `vpndmzvn` and `vnetpjXX`, and the IPSet names listed below (and `vxlan_peers` in cluster mode). Do not use these names for your own objects. If any of them already exists, the first run of `01_networkSetup.sh` stops before changing anything; existing objects are never reused.

- **Data sent outside**
  - The scripts send an installation ID and phase markers to the MSL Setup probe server, and the Pritunl VM validation uses it to check UDP port forwarding. See the "Data Sent" page for the exact contents.

- **Remove tenant VMs/CTs first**
  - Before `01_networkSetup.sh --restore` or `99_uninstall.sh`, delete the VMs/CTs attached to `vnetpjXX` (including DHCP CTs created by `msldhcp`) or move their NICs to another bridge.

## Recovery Scenarios

| Situation | Command |
|---|---|
| `01_networkSetup.sh` failed and you want to go back to the pre-run state | `./01_networkSetup.sh --restore` |
| `01_networkSetup.sh` failed and you want to try again | `./01_networkSetup.sh` (restores first, then rebuilds) |
| `02_vpnSetup.sh` failed and you want to remove the Pritunl VM | `./0201_createPritunlVM.sh --destroy` |
| `02_vpnSetup.sh` failed and you want to try again | `./02_vpnSetup.sh` (the previous Pritunl VM is destroyed and recreated) |
| Remove the self-care portal (Corporate edition) | `./0301_setupSelfCarePortal.sh --restore` |
| Remove everything | `./99_uninstall.sh` |

In cluster mode, run `0102_setupNetwork.sh` only through `01_networkSetup.sh` / `99_uninstall.sh`; it refuses to run on its own while cluster mode is enabled.

## Complete List of What MSL Setup Creates or Changes

### Proxmox cluster configuration (`0102_setupNetwork.sh`)

- **SDN zones** (VXLAN): `vpndmz`, `devpjXX` (XX = 01 … NUM_PJ; NUM_PJ is 2 / 4 / 8 / 16)
- **SDN VNets**: `vpndmzvn`, `vnetpjXX`
- **SDN subnets**: `VPNDMZ_CIDR` (under `vpndmzvn`), `PJXX_CIDR` with a DHCP range (under `vnetpjXX`)
- **SDN apply**: `pvesh set /cluster/sdn` is run, which also applies any SDN changes that were pending in the GUI.
- **Firewall IPSets**: `devpjs`, `mainlan`, `vpn_guest_pool`, `all_private_ip`
- **Datacenter firewall options**: `enable=1`
- **Host firewall options** (the node where you run the scripts): `enable=1`, `nftables=1`
- **Datacenter firewall rules** (comment → rule):
  - `MSLSetup Allow Spice/ssh/https from external network to DC` — IN from `+dc/all_private_ip` to TCP 3128 / 22 / 8006 (keeps the Proxmox GUI reachable once the firewall is enabled)
  - `MSLSetup Drop devpjs to all private networks` — FORWARD DROP `+dc/devpjs` → `+dc/all_private_ip`
  - `MSLSetup Allow DNS UDP/TCP to <DNS_IP>` — FORWARD ACCEPT `+dc/devpjs` → DNS 53 (only when DNS_IP1 / DNS_IP2 is a private address)
  - `MSLSetup Allow intra-vnet PJXX` — FORWARD ACCEPT `+sdn/vnetpjXX-all` → same
  - `MSLSetup Disallow internet access for PJXX` — FORWARD DROP from `+sdn/vnetpjXX-all` (created **disabled**; enable it per project if needed)
  - `MSLSetup ICMP Prtn VPNDMZ GW` / `DEVPJS` / `MAINLAN ANY` — ICMP rules used only during Pritunl VM validation (created disabled, enabled temporarily by `0201_createPritunlVM.sh`)
- **Auto groups referenced by the rules** (not created by MSL Setup): `+sdn/vnetpjXX-all`, `+sdn/vnetpjXX-gateway`, `+sdn/vpndmzvn-gateway`, `+sdn/vpndmzvn-no-gateway`

### Host files and network (`0102_setupNetwork.sh`)

- `/etc/network/if-up.d/mslsetup-vxlan-gw`, `/etc/network/if-down.d/mslsetup-vxlan-gw` — add/remove the gateway IPs on `vpndmzvn` / `vnetpjXX` and the return route `VPN_POOL via PT_EG_IP`. `ifreload -a` is run to apply them.
- `/usr/local/bin/msldhcp` — optional helper command for tenant DHCP (see below)

### Cluster mode only (`0103_clusterSetup.sh` / `mslcm`)

- `/usr/local/bin/mslcm` and `/etc/pve/mslsetup/` (`.env`, `cluster.env`) on the cluster file system
- On every member node: `keepalived` and `arping` (installed only if missing; recorded in `/var/lib/mslsetup/msl-installed-packages`), `/etc/keepalived/keepalived.conf`, `/usr/local/bin/msl-vip-hook.sh`
- Host firewall options on the other nodes: `enable=1`, `nftables=1`
- SDN zone `peers`: the member nodes' IPs are added to `vpndmz` / `devpjXX`
- Firewall IPSet `vxlan_peers`; Datacenter firewall rules `MSLSetup VXLAN UDP/4789 Between VXLAN Peers` and `MSLSetup VRRP Between VXLAN Peers`
- The `mslsetup-vxlan-gw` hooks are turned into no-ops while keepalived owns the gateway IPs (VIP)

### Pritunl VM (`0201_createPritunlVM.sh` / `0202_configurePritunl.sh`)

- One VM (VMID: first free ID from 100) on the storage you select, with a VM snapshot `msl-phase3-*` and VM notes that contain the Pritunl configuration and initial credentials
- `/var/lib/vz/snippets/pritunl-vm-<VMID>-userdata.yml` (cloud-init user-data; needed while the VM exists)
- `/var/lib/vz/template/iso/almalinux-9-genericcloud-latest.x86_64.qcow2` (image cache)
- root's SSH key pair (`~/.ssh/id_ed25519`) — generated only if root has no key yet
- `~/.ssh/known_hosts` entry for the Pritunl VM

### Network diagram and prerequisites (`00_configNetwork.sh`)

- `/usr/share/pve-manager/images/msl-setup-network-diagram.svg` and a "MSL Setup - Network Diagram" block appended to the node notes
- Packages installed only if missing: `jq`, `python3-urwid`

### Tenant DHCP (`msldhcp`, optional)

- A DHCP-only LXC CT per VNet (VMID chosen by you)
- On the node where it runs: `msl-dhcp-export-all.path` / `.service` (systemd), `/usr/local/sbin/msl-dhcp-export-all`, `/var/lib/mslsetup/dhcp/`

### Self-care portal (Corporate edition, `0301_setupSelfCarePortal.sh`)

- Pools `pjXX` (with the storages you select), groups `PjXXAdmins`, users `pjXXAdmin@pve`
- ACL: `PVEAdmin` for `PjXXAdmins` on `/pool/pjXX` and `/sdn/zones/devpjXX`
- Datacenter firewall rules `MSLSetup Selfcare PJXX GUI Access` — IN from `+dc/vpn_guest_pool` to `+sdn/vnetpjXX-gateway` TCP 8006

### Files in the installation directory

- `.env`, `.uuid`, `.last_created_vmid`, `logs/`, `backup/` (previous `.env` files), `sdn_backup/`, `rbac_backup/`, `docs/generated/`, `docs/pritunl_config_reference.md`

## What Restore and Uninstall Put Back

| Item | Removed / restored by |
|---|---|
| MSL Setup's SDN zones / VNets / subnets / IPSets (by name, with the settings saved at install) | `0102 --restore` (objects with other names are kept — see Key Points) |
| Datacenter / host firewall options (the node where you run the scripts) | `0102 --restore` (set back to the backed-up values) |
| `MSLSetup` Datacenter firewall rules (0102) | `0102 --restore` (matched by comment) |
| Gateway hooks, gateway IPs, return route | `0102 --restore` |
| `/usr/local/bin/msldhcp` and the msldhcp host units / files | `0102 --restore` (on the node where it runs) |
| `sdn_backup/` | deleted after a successful `0102 --restore` |
| Cluster: keepalived config, hook, packages installed by MSL Setup, `vxlan_peers`, VXLAN / VRRP rules, zone peers, `mslcm`, `/etc/pve/mslsetup/` | `0103 --restore` (`mslcm del-node` / `disable-cluster`) |
| Cluster: host firewall options on the other nodes | `0103 --restore` (set back to the values recorded before `add-node` changed them) |
| Pritunl VM, its snapshot, cloud-init snippet, `known_hosts` entry | `0201 --destroy` |
| Self-care pools / groups / users / ACL / `MSLSetup Selfcare` rules, `rbac_backup/` | `0301 --restore` |
| Network diagram SVG and the node notes block | `99_uninstall.sh` (Step 5) |

## What Is Left After Uninstall

- The cloud image cache (`/var/lib/vz/template/iso/almalinux-9-genericcloud-latest.x86_64.qcow2`) — delete it from the ISO storage if no longer needed
- Packages installed by `00_configNetwork.sh` (`jq`, `python3-urwid`; version 2.1.4 and earlier also installed `uuid-runtime`, `ipcalc` and `zip`)
- root's SSH key pair, if MSL Setup generated it
- DHCP CTs created with `msldhcp` — you delete them before uninstalling
- Files in the installation directory (`.env`, `.uuid`, `logs/`, `backup/`, `docs/generated/`, …)
- NetBird edition: the saved data and certificate (`nb_data_backup/` and `nb_cert_backup/` in the installation directory) — they contain secrets. If you do not reinstall, delete them with the commands shown at the end of `99_uninstall.sh`
- If `keepalived` was already installed before MSL Setup, it stays installed, but `/etc/keepalived/keepalived.conf` was overwritten by MSL Setup and is removed on restore

## Known Limitations

- Changes you make to the Datacenter / host firewall options while MSL Setup is installed are reverted by re-run, restore and uninstall. SDN zones, VNets, subnets and IPSets you create with other names than the reserved ones are kept (see Key Points).
- In cluster mode, MSL Setup overwrites an existing `/etc/keepalived/keepalived.conf` and, on restore, stops keepalived and removes that file. Do not use MSL Setup cluster mode on hosts that run their own keepalived / VRRP on the host.
- `msldhcp` host files are removed only on the node where `0102 --restore` runs.
