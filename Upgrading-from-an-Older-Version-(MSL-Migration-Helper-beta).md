An older version of MSL Setup is upgraded by uninstalling it and installing the new one. `mslmigrate` keeps the network settings of your tenant VMs / CTs during this, and shows which of your own firewall and network settings are missing afterwards, so that you can put them back.

> **Beta.** Read [What has been tested](#what-has-been-tested) first, and back up the VMs / CTs you cannot lose.

## Do you need this?

| Installed version | What to do |
|---|---|
| v2.2.0 or later | Not needed. Extract the new version over the directory you installed from, or run `git pull` there (see "Upgrade" in the README and the release notes) |
| v2.0.0 – v2.1.4 | Follow this page |
| v1.x | Not supported by `mslmigrate`. Uninstall v1.x and install the new version |

## What is kept

| | |
|---|---|
| **Put back by `mslmigrate`** | The NICs of the VMs / CTs on `vnetpjNN` (exactly the same lines), their pools, and their running state |
| **Put back by you, one by one** | Firewall rules, IPSets, aliases and security groups (`fw-restore`) |
| **Only shown** | Firewall options, `/etc/network/interfaces`, routes, keepalived (`net-diff`) |
| **Not kept** | The VPN server with its users and devices: `99_uninstall.sh` deletes it. Hand out new VPN profiles after the upgrade |

Not handled: VM / CT templates, firewall rules set on a VNet, and your own VMs / CTs on `vpndmzvn` (the last one is shown as a note).

## Before you start

- **Time**: the tenant VMs / CTs are down from step 2 to step 5.
- Run everything as root on the node where MSL Setup is installed. All cluster nodes must be online and reachable by ssh as root from this node.
- VMs / CTs managed by Proxmox HA: set them to `ignored` first.
- **DHCP CTs made with `msldhcp`**: delete them now and make them again after the upgrade. `99_uninstall.sh` removes their files on the host.
- **Do not extract the new version, and do not run `git pull`, before step 3 is finished.** The directory in the new zip is `msl-setup` and overwrites an old one with the same name. Step 3 needs the old `99_uninstall.sh`.
- **Clusters with a QDevice**: uninstalling v2.1.4 or earlier fails partway. Please open a [GitHub Issue](https://github.com/zelogx/msl-setup/issues) before you start.

## Steps

### 1. Get the command and write down the old settings

```bash
mkdir -p -m 700 /root/mslmigrate
curl -fsSL -o /root/mslmigrate/mslmigrate https://raw.githubusercontent.com/zelogx/msl-setup/main/mslmigrate
chmod 755 /root/mslmigrate/mslmigrate

# In the directory of the OLD version
cp .env /root/mslmigrate/old.env
grep -E '^(NUM_PJ|PJALL_CIDR|VPNDMZ_CIDR|VPN_POOL)=' .env
```

### 2. Save the settings and move the VMs / CTs

```bash
/root/mslmigrate/mslmigrate export --dry-run   # saves a snapshot and lists the VMs / CTs; changes nothing
/root/mslmigrate/mslmigrate export
```

After you answer `y`, the command

1. makes temporary bridges `vmbrpjNN` on every node. They have no port and no address, so a VM / CT started by mistake cannot reach anything outside;
2. shuts down the VMs / CTs in the list. It never forces a stop;
3. changes the bridge of their NICs to `vmbrpjNN` and takes them out of their pools.

If a VM / CT does not stop, stop it yourself and run `mslmigrate export --resume`.

**To cancel** at any time before step 3, run `mslmigrate restore-nics`. Everything goes back to how it was.

### 3. Uninstall the old version

In the directory of the **old** version:

```bash
./99_uninstall.sh en
```

### 4. Install the new version

If the directory of the old version is named `msl-setup`, rename it, then get the new version.

```bash
mv msl-setup msl-setup.old    # only if it has that name
# Personal edition
git clone https://github.com/zelogx/msl-setup.git
# Pro Corporate edition
unzip msl-setup-pro-x.x.x_corporate.zip
cd msl-setup
```

Install it as usual. In `00_configNetwork.sh`, choose CUSTOM and enter the **same `NUM_PJ` and `PJALL_CIDR`** as in step 1. The addresses inside your VMs / CTs do not change, so with other values they cannot communicate.

```bash
./00_configNetwork.sh en
./01_networkSetup.sh en
# Check the router settings shown at the end
./02_vpnSetup.sh en
# Pro Corporate only. Do this before step 5, so that the pools exist
./0301_setupSelfCarePortal.sh en
```

### 5. Put the VMs / CTs back

```bash
/root/mslmigrate/mslmigrate restore-nics
```

The NICs get their original lines, the VMs / CTs go back to their pools, those that were running are started, and the temporary bridges are removed. If something could not be done, the command says so; fix it and run the same command again.

### 6. Move your own gateway hooks

If you had edited `msl-vip-hook.sh` or `mslsetup-vxlan-gw` directly, your lines are gone. They are in the output of `mslmigrate net-diff` (lines starting with `-`). Put them in `/etc/pve/mslsetup/msl-gw-hook.local.sh`, which is kept on re-run and uninstall. See [Extension Point: User Hook](https://github.com/zelogx/msl-setup/wiki/Extension-Point:-User-Hook-%28msl%E2%80%90gw%E2%80%90hook.local.sh%29).

### 7. Check your firewall rules

```bash
/root/mslmigrate/mslmigrate fw-show
```

| Mark | Meaning |
|---|---|
| `=N` | The same rule is now at position N |
| `~N` | The same rule is at N, but enabled / disabled differs |
| `+` | The rule is not there now |
| `new:` | Rules that were not there before, such as those added by the new version |
| `MSL` | The comment starts with `MSL`: a rule of MSL Setup. **Do not put these back**; the new version made its own |

A rule that still exists can be at another position than before, because the new rules of MSL Setup are added above it. The order matters: the first rule that matches is used.

To put back your own rules:

```bash
/root/mslmigrate/mslmigrate fw-restore                  # everything
/root/mslmigrate/mslmigrate fw-restore --scope cluster  # one place: cluster, node:NAME, guest:VMID, group:NAME
```

| Input | Action |
|---|---|
| `20` | Add old rule 20 at the end |
| `20 to 5` | Add old rule 20 at position 5 |
| `m 12 5` | Move the rule that is now at 12 to 5 |
| empty or `q` | Finish this place |

Be careful not to put an ACCEPT rule above the DROP rules of MSL Setup unless you mean it: it can open a path between tenants.

### 8. Check the rest

```bash
/root/mslmigrate/mslmigrate net-diff
```

Differences in addresses and routes made by MSL Setup are normal. Look for the lines you had added yourself.

### 9. Clean up

When everything works, delete the snapshots. They contain secrets such as the keepalived password.

```bash
rm -r /root/mslmigrate
```

## Known issues

- **Large IPSets are slow.** Entries are added one by one: an IPSet with 3500 entries, such as a list of the addresses of a country, takes about 20 – 30 minutes. The progress is shown every 100 entries. If you have a script that makes the IPSet, running that instead may be faster.
- The messages are in English only.

## What has been tested

| | |
|---|---|
| **Tested** | 2-node cluster with a QDevice, 4 stopped VMs, Pro Corporate (with pools), from v2.0.1 (Pritunl) to v2.2.3 (NetBird).<br>3-node cluster (reinstall of the same version): CTs, shutdown and start of running VMs / CTs, guests on another node, `--resume` and cancel with a VM that does not stop, firewall rules, aliases, IPSets and security groups put back in their original positions.<br>Single node, from v2.1.4 to the new version (network only, without the VPN server): the same checks with a running VM and CT |
| **Not tested on real hosts yet** | VMs / CTs in HA |

The command was revised after the first test (the 2-node cluster). With the revised version, pools have been tested with a simulated Proxmox VE only.

Please report problems in [GitHub Issues](https://github.com/zelogx/msl-setup/issues). Do not attach the snapshots: they contain secrets.
