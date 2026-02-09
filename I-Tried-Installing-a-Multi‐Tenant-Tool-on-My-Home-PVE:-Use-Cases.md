## I Tried Installing a Multi-Tenant Tool on My Home PVE: Use Cases

This time, I wanted to upgrade my home Proxmox environment (from 9.0.11 to 9.1.4), so I first set up PBS and backed up all containers and VMs.
While I was doing the upgrade, I also decided to try installing a multi-tenant tool called **MSL Setup**.
**It seems that moving back from public cloud to private infrastructure is becoming popular again,** and this article is also about a private cloud setup.

## What Is a Multi-Tenant Tool?
This is my own simplified understanding based on somewhat limited networking knowledge, but in short, it looks like this:

![Network2.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/4281571/71a6e786-a11f-4dc0-97ee-6c302b586edf.png)

- Proxmox originally has a network segment called `vmbr0`. Here, I will call this the **Main segment**. Normally, many VMs are created on this segment.
- A multi-tenant tool creates multiple new network segments (for example, A and B). Each of these segments is referred to as a *tenant*. Because tenants A and B can coexist, this becomes a multi-tenant setup. It seems that up to 16 tenants can be created.
- VMs are placed into each segment. As a result, for example, VMs in segment A (VM1, VM2) and VMs in segment B (VM3) can no longer communicate directly with each other. Communication to VMs in the Main segment (VM4, VM5) is also blocked.
- As a way to access the VMs placed in each segment (A, B), a VPN server equipped with OpenVPN and WireGuard—called **Pritunl**—is automatically created as well.

## So, What’s Actually Useful About This?
Here are some immediate ideas that came to mind:

### A. Safely Hosting VMs Exposed to the Internet or VPN Users
- Even if VM1, VM2, or VM3 are exposed to the internet and one of them gets infected by a virus, that VM (VM1, VM2, or VM3) cannot communicate with anything else. This keeps other VMs safe.
- This is extremely effective as a countermeasure against viruses and ransomware.

### B. Managing Multiple Projects on a Single Proxmox Host
- VM1, VM2, or VM3 can be exposed to VPN users and used as isolated environments for development teams.
- Since up to 16 tenants can be created, one tenant could be used for a CI/CD environment, another for staging, and yet another for PoC or demo purposes.

### C. Splitting a Company-Wide AI Server by Branch and Customizing via RAG
- For example, VMs running LLMs for each branch office can be hosted on a powerful headquarters server equipped with GPUs or NPUs.
- Each branch connects via VPN, while CPU and GPU resources are shared across branches.

### D. Ideal for Demo Environments
- When demoing applications that are not inherently multi-tenant, this can be used as a platform to run demos for multiple customers.
- Even when demoing applications that *are* multi-tenant, if you want customers to experience tenant separation, you can host application VMs inside each tenant.
- Because VMs inside each tenant cannot communicate with VMs in the Main segment by design, demo environments can be hosted safely.

These are just some of the possibilities.

**There seem to be many more potential use cases.**
Combined with Proxmox snapshot and backup features, recovery can be done very quickly.
This kind of environment is particularly useful not just when you can split into multiple tenants, but when it is essential that tenants cannot see or reach each other.

## Next Time: The Actual Installation
Next time, I will cover the actual installation process.

https://qiita.com/masa-555/items/2f0b0c1de67de1a649a6

## Summary
This article provides a rough overview of the *use cases* for **MSL Setup**, a multi-tenant tool that I introduced while upgrading my home Proxmox (PVE) environment.
MSL Setup allows you to create multiple tenants (independent network segments) separate from Proxmox’s existing network (`vmbr0`, the Main segment), and to place VMs within those tenants so that direct communication between tenants—and with the Main segment—is blocked.
In addition, Pritunl (OpenVPN/WireGuard) VPN servers are automatically prepared as entry points for each tenant.
This makes scenarios such as isolating internet-facing VMs (preventing lateral spread in case of infection), running multiple projects in parallel, splitting AI environments by branch, and providing per-customer demo environments far more practical—based on the principle of “not visible” and “not reachable.”
Next time, I’ll move on to the actual installation steps.

The multi-tenant tool was introduced in the following places:

Reddit #1:

https://www.reddit.com/r/Proxmox/comments/1p8s048/anyone_else_running_multiple_isolated_dev/

Reddit #2:

https://www.reddit.com/r/Proxmox/comments/1psu4cl/followup_perproject_proxmox_gui_access_over_vpn/

Official website:

https://www.zelogx.com

Download page (GitHub repository):

https://github.com/zelogx/msl-setup
