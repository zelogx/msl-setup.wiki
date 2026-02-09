# Impact on Existing Environment

This MSL Setup is designed to avoid affecting existing environments. All resources created or modified by MSL are fully listed in the supplement section. It detects and backs up existing settings, limits changes to the required scope only, and provides recovery paths to return to the original state at any time.

## Execution Flow
Each script runs the following child scripts (0203 runs standalone).
```
01_networkSetup.sh
├─ 0101_checkConfigNetwork.sh  # Existing network discovery + interactive .env generation + SVG
└─ 0102_setupNetwork.sh         # SDN/Firewall/Route setup + backup/restore

02_vpnSetup.sh
├─ 0201_createPritunlVM.sh      # AlmaLinux cloud-init VM create/destroy + basic validation
└─ 0202_configurePritunl.sh     # Pritunl/MongoDB setup + security hardening + auto config

0203_setupSelfCarePortal.sh     # Proxmox RBAC self-care setup (pools/groups/users/ACL)
```

## Key Points (Read First)

- **Minimize impact on existing environments**
  - Proposes and detects ranges to avoid overlap with existing networks.
  - Changes are limited to what is required for the MSL configuration.

- **Always recoverable**
  - `99_uninstall.sh` removes the configuration added by MSL Setup and is intended to return to the pre-run state.
  - Even if `01_networkSetup.sh` fails mid-way, `0102_setupNetwork.sh --restore` restores the pre-run state.
  - After `02_vpnSetup.sh`, `0201_createPritunlVM.sh --destroy` can remove all Pritunl VM-related changes.

## Recovery Scenarios

### 1. If 01_networkSetup.sh failed and you want to revert
- Restore to the pre-run state:
  - 0102_setupNetwork.sh --restore

### 2. If 01_networkSetup.sh failed and you want to re-run
- Automatically restore, then re-run:
  - 0102_setupNetwork.sh

### 3. If 02_vpnSetup.sh failed and you want to revert
- Remove the Pritunl VM to revert:
  - 0201_createPritunlVM.sh --destroy

### 4. If 02_vpnSetup.sh failed and you want to re-run
- Automatically restore, then re-run:
  - 02_vpnSetup.sh

### 5. If you want to remove everything
- Fully remove MSL configuration:
  - 99_uninstall.sh

## Supplement

- All operations are based on backup.
- Designed to minimize impact on existing networks and VMs.
- Even in worst-case situations, you can always return to the original state.

## Complete List of VNet/IPSet/Zone Names and Other Settings Used by MSL

**Conclusion: MSL only creates, references, or modifies the items listed below. Names or settings not listed here are not used.**

### SDN Zone Names (created)

- vpndmz
- devpjXX (XX is 01, 02, ... , NUM_PJ; NUM_PJ is 2/4/8/16)

### SDN VNet Names (created)

- vpndmzvn
- vnetpjXX (XX is 01, 02, ... , NUM_PJ)

### Firewall IPSet Names (created)

- devpjs
- mainlan
- vpn_guest_pool
- all_private_ip

### Auto Group Names Referenced in Firewall Rules (reference only)

- +sdn/vnetpjXX-all (allow intra-VNet traffic)
- +sdn/vpndmzvn-no-gateway
- +sdn/vpndmzvn-gateway
- +dc/devpjs
- +dc/all_private_ip
- +dc/mainlan

### SDN Subnets (created)

- VPNDMZ_CIDR (under vpndmzvn)
- PJxx_CIDR (under vnetpjXX, for NUM_PJ projects)

### Firewall Settings (created/modified)

- Datacenter Firewall Options: enable=1
- Node Firewall Options: enable=1, nftables=1
- Host-level Firewall Rules (FORWARD/IN)
  - DROP devpjs -> all_private_ip
  - Allow devpjs -> DNS_IP1/DNS_IP2 on 53/tcp,udp (only if DNS is private)
  - Allow intra-vnet traffic (+sdn/vnetpjXX-all -> +sdn/vnetpjXX-all)
  - ICMP validation rules (to vpndmzvn gateway, devpjs, mainlan)

### Route Settings (created/modified)

- VPN_POOL -> PT_EG_IP return route (via vpndmzvn)

### .env Entries (created/modified)

- ICMP_RULE_COMMENT1
- ICMP_RULE_COMMENT2
- ICMP_RULE_COMMENT3

## Guarantees

- No creation, modification, or deletion of VNet/IPSet/Zone names beyond this list.
- Existing VNet/IPSet/Zone names are preserved.
- Backup/restore operations assume the MSL-managed scope only.
