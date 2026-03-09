# Environmental Integrity & System Impact Report

The MSL Setup is architected with a **"Non-Destructive First"** philosophy. Every modification is scoped, audited, and fully reversible. This document outlines the precise boundaries of MSL's operations and our commitment to preserving your existing Proxmox VE configuration.

**"Non-Destructive First"** philosophy is depicted as below.
<img width="1019" height="527" alt="non destructive first" src="https://github.com/user-attachments/assets/ea4fe7d6-10e6-463a-a552-8c15cf6fab8c" />

## Logical Orchestration Flow
MSL operates through a modular execution chain, ensuring state validation at every step.

```text
00_configNetwork.sh            $ Automated Network Configurator + .env Generation + SVG Mapping

01_networkSetup.sh
└─ 0102_setupNetwork.sh        # SDN/Firewall/Routing Provisioning + Atomic Backup/Restore

02_vpnSetup.sh
├─ 0201_createPritunlVM.sh      # AlmaLinux Cloud-init Deployment + Pre-flight Validation
└─ 0202_configurePritunl.sh     # Service Hardening + Automated Security Provisioning

0203_setupSelfCarePortal.sh     # Proxmox RBAC Virtualization (Pools/Groups/Users/ACLs)
```

## Core Safety Principles

- **Zero-Overlap Architecture**
  - MSL proactively detects existing network ranges to prevent addressing conflicts.
  - System modifications are strictly confined to the resources required for the MSL environment.
- **State-Point Recovery (Guaranteed)**
  - `99_uninstall.sh`: A dedicated teardown script designed to purge MSL-specific configurations and revert the system to its pre-installation state.
  - `0102_setupNetwork.sh --restore`: Provides immediate recovery to the original state in the event of a Phase 1 failure.
  - `0201_createPritunlVM.sh --destroy`: Instant decommissioning of the VPN stack and associated resources.

## Recovery & Rollback Scenarios

### 1. Phase 1 (Network) Reversion
- To revert all changes made during network provisioning:
  - `0102_setupNetwork.sh --restore`

### 2. Phase 1 (Network) Re-attempt
- To clean the environment and restart the network setup:
  - `0102_setupNetwork.sh` (Auto-detects and triggers restoration before re-run)

### 3. Phase 2 (VPN) Reversion
- To decommission the Pritunl infrastructure:
  - `0201_createPritunlVM.sh --destroy`

### 4. Phase 2 (VPN) Re-attempt
- To purge the existing VPN instance and re-deploy:
  - `02_vpnSetup.sh`

### 5. Complete System Restoration
- To remove the entire MSL ecosystem from your host:
  - `99_uninstall.sh`

## Technical Specifications & Scope

**Statement of Constraints: MSL Setup only interacts with the specific resources identified below. Any resource, name, or setting not explicitly listed remains untouched by this script.**

### SDN Infrastructure (Scoped Creation)
- **Zone Names:**
  - `vpndmz`
  - `devpjXX` (Where XX is 01, 02, ... up to 16)
- **VNet Names:**
  - `vpndmzvn`
  - `vnetpjXX` (Where XX is 01, 02, ... up to 16)

### Security Definitions (IPSet Creation)
- `devpjs`
- `mainlan`
- `vpn_guest_pool`
- `all_private_ip`

### Logical Groups (Reference Only)
MSL references these auto-generated groups for firewall orchestration:
- `+sdn/vnetpjXX-all` (Intra-VNet isolation)
- `+sdn/vpndmzvn-no-gateway` / `+sdn/vpndmzvn-gateway`
- `+dc/devpjs`, `+dc/all_private_ip`, `+dc/mainlan`

### Network Layer (Addressing)
- **SDN Subnets:** `VPNDMZ_CIDR` and `PJxx_CIDR` assigned to their respective VNets.
- **Routing:** A specific return route from `VPN_POOL` to `PT_EG_IP` via `vpndmzvn`.

### Firewall Policy (Managed Configuration)
- **Global Options:** `Datacenter Firewall: enable=1`, `Node Firewall: enable=1`, `nftables=1`.
- **Host-Level Rules:**
  - Inter-tenant isolation: `DROP devpjs -> all_private_ip`.
  - DNS Access: Explicit allow for `53/tcp,udp` to internal resolvers.
  - Validation: ICMP rules for gateway and management network health checks.

### Environment Variable Injection (.env)
- Automated generation of `ICMP_RULE_COMMENT` tags for rule identification.

## Immutable Guarantees
1. **Scope Integrity:** No VNet, Zone, or IPSet outside this list will be created, modified, or deleted.
2. **Preservation:** All pre-existing network bridges (e.g., `vmbr0`) and configurations remain untouched.
3. **Atomic Backups:** Every destructive action is preceded by a state backup, ensuring that the **"original state"** is always an available destination.