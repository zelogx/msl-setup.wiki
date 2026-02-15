# 2026 Edition: Proxmox Multi-Tenant / VPC Platform Landscape (Opinionated)

> Are you *really* trying to build a carrier-grade cloud on the 1–3 boxes in your homelab?  
> This page is an opinionated map of the options for building multi-tenant / VPC-like setups on top of Proxmox VE.

This document classifies and organizes solutions for building multi-tenant environments or VPC (Virtual Private Cloud) style setups on Proxmox VE, from a practical, hands-on point of view.

> Disclaimer: This is a personal, opinionated classification. Treat it as one data point when designing your own architecture.

---

## 1. Billing Layer: Hosting & Billing Suites

**Heavyweight tools focused on “public cloud business” — charging, contracts, and customer lifecycle.**

- **Typical tools**:  
  [WHMCS](https://www.whmcs.com/) (+ Proxmox Module),  
  [HostBill](https://hostbillapp.com/),  
  [Blesta](https://www.blesta.com/)
- **Target**: Commercial VPS providers  
- **Network requirements**: Core / spine / leaf switches at datacenter or carrier scale  
- **Characteristics**:
  - Industry-standard billing platforms with Proxmox add-on modules
  - Very strong subscription / contract / invoicing features
- **Reality**:
  - L2 isolation and SDN are usually assumed to be “already done on the physical switching side”.
  - You’re expected to understand classic DC networking, including separation of control / data planes.

---

## 2. Panel Layer: Lightweight Panels / OSS Portals

**Hide the native PVE GUI and expose a simplified VPS portal to end-users.**

- **Typical tools**:  
  [Virtualizor](https://www.virtualizor.com/),  
  CloudCaptain,  
  Proxmox VE Manager (various OSS projects)
- **Target**: Small-scale VPS providers, internal dev environments with self-service
- **Network requirements**: Enterprise-grade L2/L3 switches
- **Characteristics**:
  - **Virtualizor**: User-facing panel where customers can reinstall OS, open a VNC console, check resource usage, etc. Designed so that the customer can do almost everything by themselves.
  - **CloudCaptain**: Multi-hypervisor capable, requires its own agents.
  - **Proxmox VE Manager**: Lightweight OSS portal. Uses the PVE API to offer start/stop and console access for VMs.
- **Reality**:
  - Network isolation typically depends on how you configure VLANs / physical switches.
  - Automated SDN provisioning is often out of scope; most panels assume the underlying network is already carved up correctly.

---

## 3. VDC Layer: Virtual Datacenter Wholesalers

**Heavy IaaS extensions that sell “Virtual Datacenters (VDCs)” on top of Proxmox.**

- **Typical tools**:  
  [MultiPortal](https://multiportal.io/) (Proxmox-centric, vCloud Director-style)
- **Target**: Carriers and large MSPs
- **Characteristics**:
  - Default three-tier model: `Service Provider → Reseller → Tenant`
  - Tenants get a resource pool and can build their own VMs and networks inside it, enjoying a VPC-like experience.
- **Backend**:
  - VXLAN / SDN provisioning is the star feature.
  - Can aggregate and manage multiple Proxmox locations as a single platform.
- **Weaknesses**:
  - Very heavy to deploy. Requires a dedicated full stack, so “just dropping it into your existing lab” is rarely realistic.

---

## 4. IaaS Abstraction Layer: Next-Gen Orchestrators

**Multi-hypervisor monsters that treat the hypervisor as just another pluggable component.**

- **Typical tools**:  
  [OpenNebula](https://opennebula.io/),  
  [Apache CloudStack](https://cloudstack.apache.org/)
- **Target**: Large enterprise private clouds, carrier backends
- **Characteristics**:
  - Provide their own SDN stack and automatically provision networks.
- **Weaknesses**:
  - Effectively like putting **“another giant OS”** on top of Proxmox.  
  - Learning and building can take weeks or months; it often ends up as over-engineering for small deployments.

---

# The Awkward Gap in the Market

Right now, there’s a noticeable gap:

> Tools that **keep Proxmox’s strengths**, but still let you build a **secure, tenant-isolated environment with one command**, *without* being an SDN/VLAN guru.

For 1–3 node on-prem setups, dev environments, and even “serious toys for grown-ups”, a fifth option starts to make sense.

---

## 5. The Pragmatic Option – MSL Setup: Network-Isolation-First

**“Don’t reinvent a control panel. Just detach the network from the physical LAN properly.”**

- **Build speed**: Shell scripts take roughly 10–20 minutes to stand up the whole framework.
- **Non-destructive**:
  - Works *next to* your existing VMs.
  - Creates up to 16 isolated tenant segments without touching existing workloads.
  - The only extra resource overhead is essentially a single Pritunl VM (VPN hub).
- **Network model**:
  - **Plain home-grade unmanaged L2 switch is enough.**  
  - Proxmox VE’s built-in SDN is pre-configured by the scripts to create L2-isolated tenant networks.
  - Admins don’t need to dive deep into SDN/VLAN theory to get properly isolated tenant segments.
- **UI / operations**:
  - No custom panel: it intentionally reuses **Proxmox’s native RBAC**.
  - When needed, you can safely expose a “tenant-only” Proxmox view where users see only their own VMs and resources.
- **Design philosophy**:
  - Not about orchestrating dozens of nodes.
  - Focused on **safely multi-tenanting a single Proxmox host** for multiple projects / teams.
- **Resource controls**:
  - CPU / memory / disk quota support (using native Proxmox constructs; more on the roadmap).

---

## Related Resources

- GitHub (MSL Setup):  
  https://github.com/zelogx/msl-setup  

- Official Website – Quickstart:  
  https://www.zelogx.com/documents/readme/#quickstart  

- MSL Setup Wiki (this document is part of the Wiki):  
  https://github.com/zelogx/msl-setup/wiki