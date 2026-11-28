## I Tried Installing a Multi-Tenant Tool on My Home PVE – Install Edition

This time, I wanted to upgrade my home Proxmox environment (from 9.0.11 to 9.1.4),  
so I first deployed PBS and backed up all containers and VMs.

While doing the upgrade, I also decided to install a multi-tenant tool called **MSL Setup**.  
Although it seems that a shift from public cloud back to private environments is becoming popular,  
this article is, once again, about a **private cloud** setup.

## The Previous Article Covered Use Cases
Please refer to the following article for the use case discussion:

https://qiita.com/masa-555/items/0f58a8c8da93db0ffdeb

## This Time: Actual Installation Guide
Below is the installation process I followed.

### Environment Used
- **Proxmox 9.0.11**  
  **A large number of VMs were already deployed on vmbr0.**
  Internet connectivity is required.
- **Knowledge of Internet router configuration**  
  Static routes and port forwarding are required during installation.
- **MSL Setup Personal**  
  https://www.zelogx.com/ja/
- *(Not strictly required, but recommended)*  
  VMs were already backed up using PBS.  
  (I may write another article about backing up the Proxmox host itself to PBS, but not this time.)

## Installation Steps
The official installation guide is available here:

https://github.com/zelogx/msl-setup/blob/main/README_jp.md

Below is the actual procedure I followed.

### 1. Log in to Proxmox as root

### 2. Install required packages and download MSL Setup

```bash
apt update -y
apt install -y git jq python3-urwid zip
git clone https://github.com/zelogx/msl-setup.git
cd msl-setup
./00_configNetwork.sh
```

At this point, the installation begins.

#### 2.1 Interactive Network Address Configuration
You will be guided through interactive prompts to specify network addresses and related settings.
Follow the diagrams and explanations displayed on the screen.

![qiita_jp.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/4281571/f24ca495-bdaf-44d6-bf3f-1d3e672ba7dc.png)

****On the screen, choose the mode (AUTO / CUSTOM) and the number of projects in a dialog, enter the ports, and press SAVE. In CUSTOM mode, use ←/→ to move to the right pane and edit the values.** In my case, AUTO with the proposed values was fine.**,  
as the default values were acceptable.

One important note:  
Make sure the final UDP port number you specify is actually available.

> During the initial interactive phase, you will be asked how many tenants to create.  
> Around **8 tenants** is a reasonable choice.  
> You will need **twice as many port forwarding entries** as the number of tenants  
> (OpenVPN + WireGuard).
>
> On my router (WXR-5950AX12), the maximum number of port forwarding rules is 32.  
> I initially chose 16 tenants, but combined with other port forwards,  
> this exceeded the limit and could not be configured.
>
> With professional-grade routers such as Yamaha models, this is likely not an issue.

#### 2.2 Applying the Configuration
Once the interactive input is complete, the actual configuration process begins.

There is nothing you need to do at this stage—just watch for errors.

If you keep an eye on the Proxmox dashboard, you can observe the installation progress in real time:  
zones being created, and host-level firewall settings being applied automatically.

The result looks like this:

```bash
Restoring to backup state (deleting added resources)...
Deleting VPN pool route........ [OK]
Deleting subnets not in backup.. [OK]
Deleting VNets not in backup.... [OK]
Deleting zones not in backup.... [OK]
        Aligning DC firewall options.... [OK]
Aligning host firewall options.. [OK]
Deleting extra host FW rules..... [OK]
Deleting IPSets not in backup.... [OK]
Creating SDN zones........ [OK]
Creating SDN VNets........ [OK]
Creating SDN subnets........ [OK]
Applying SDN configuration... [OK]
Starting IPSet creation...
Creating IPSet:  devpjs..... [OK]
Creating IPSet:  mainlan.. [OK]
Creating IPSet:  vpn_guest_pool.. [OK]
Creating IPSet:  all_private_ip..... [OK]
Setting datacenter firewall options... [OK]
[INFO] [2026-02-09 23:49:55] Enabling host firewall and nftables on node pve13...
[INFO] [2026-02-09 23:49:55]   Host firewall and nftables enabled successfully
Host firewall/nftables........... [OK]
Creating host-level FW rules.......... [OK]
Adding VPN pool route............ [OK]
```

> If you want to re-run only this step,  
> it appears that a backup is taken internally.  
> You can manually restore the previous state using the following command:
>
> `./01_networkSetup.sh jp --restore`
>
> Since you can always revert to the original state if you do not like the result,  
> the psychological barrier to trying this out is quite low.
> Simply running `./01_networkSetup.sh` again also rolls back to the initial state automatically and rebuilds from there.

> Note that once installed, 00_configNetwork.sh opens in reference mode and only shows the configured values. To change them, uninstall with 99_uninstall.sh and configure again (this also deletes the Pritunl VM).

#### 2.3 Manual Router Configuration
After the configuration completes, the process pauses and the following message appears:

```text
Manual configuration required: Router Configuration (Manual Steps Required)

========================================
Router configuration required
----------------------------------------
Please apply the following settings on your router (values expanded):

 - Static route: destination 172.19.16.0/22 -> gateway 192.168.77.60
 - Port forward (OpenVPN): 20048-20051/UDP -> 192.168.77.29
 - Port forward (WireGuard): 20052-20055/UDP -> 192.168.77.29

After completing router setup, proceed to the next phase
After completing the configuration, proceed to the next phase.
```

Follow these instructions to configure static routes and port forwarding on your internet router.
Since router configuration interfaces vary widely, details are omitted here.

> Skipping this step will prevent the VPN server from functioning correctly.  
> This step is mandatory.

#### 2.4 VPN Server Setup
Once router configuration is complete, run the next step:

```bash
./02_vpnSetup.sh jp
```

> This step automatically installs an Ubuntu VM using cloud-init,  
> and then installs Pritunl on that VM.
>
> **What makes this step impressive** is that before creating the Pritunl VM,  
> it checks reachability from the VM to each network,  
> and also verifies that port forwarding is actually working on the router.
>
> A rollback command is also available:
>
> `0201_createPritunlVM.sh --destroy`
>
> Internally, this simply stops and deletes the Pritunl VM,  
> so manual deletion is also possible.

#### 2.5 Completion Output
After the previous step finishes, you will see output like this:

```bash
===============================================
 Pritunl Configuration Reference
===============================================

The configuration reference has been saved to the
Proxmox VM notes section.

View it here:
  https://192.168.77.60:8006/#v1:0:=qemu%2F100:4:=notes

===============================================

[INFO] [2026-02-09 23:56:53]
[INFO] [2026-02-09 23:56:53] ==============================================
[INFO] [2026-02-09 23:56:53] Phase 3 Automated Setup: COMPLETED
[INFO] [2026-02-09 23:56:53] Logs: /root/dev/proxmox-msl-setup/logs/msl-setup_20260209_235250.log
[INFO] [2026-02-09 23:56:53] ==============================================
[INFO] [2026-02-09 23:56:53]
[INFO] [2026-02-09 23:56:53] Snapshot checkpoint saved for future retries

==========================================
Phase 2 Complete: VPN Setup Successful

Setup Complete!
==========================================
```

#### 2.6 Installation Complete (Personal Edition)
Open the URL shown in the console log.
In the Pritunl VM Notes section, you will find login instructions and credentials.

![qiita_pritunl_notes.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/4281571/06c73e04-004f-4283-8c95-e4204bd1842f.png)

Additionally, the host-level Notes section displays a network diagram  
showing the newly added components.

![qiita_host_notes.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/4281571/ad5dc6a0-2474-401f-97af-8e54578dbff6.png)

### 3. What to Do Next
At this point, the setup process is complete.

To access tenant VMs remotely,  
you must register users in Pritunl via the Pritunl VM UI.

To move an existing VM on `vmbr0` into an isolated network,  
shut down the VM and change its NIC from `vmbr0` to `vnetpjXX`  
(where XX is the tenant number: 00, 01, 02, ...).

You will also need to assign a static IP address from the tenant’s subnet.

**I plan to cover these operational steps in a future article.**

### 4. It’s Not Over Yet 🙂
In the Corporate edition, you can also install a self-care portal:

```bash
./0301_setupSelfCarePortal.sh en   # Language: en|jp (default: en)
```

> Surprisingly, even with the Personal edition,  
> you can manually build the self-care portal yourself.
> That process is documented here:
>
> Reddit r/Proxmox  
> https://www.reddit.com/r/Proxmox/comments/1psu4cl/followup_perproject_proxmox_gui_access_over_vpn/
>
> This command also includes a rollback option:
>
> `./0301_setupSelfCarePortal.sh --restore`
>
> Rollback may fail if VMs belong to pools or use `vnetpjXX`.  
> To ensure clean rollback, remove VMs from pools and switch NICs back to `vmbr0`.

## Summary
This article documented my experience installing **MSL Setup**,  
a multi-tenant tool, while upgrading my home Proxmox (PVE) environment.

The process consisted of two main steps:
- (1) Using an interactive wizard to confirm network design values and automatically build SDN zones, VNets, IPSets, and host firewall rules
- (2) Configuring static routes and UDP port forwarding on the router, then automatically deploying a Pritunl VPN VM

As a result, project-specific L2-isolated networks and dedicated VPN entry points  
were rapidly added to my home PVE environment.

Proxmox and VM Notes now contain configuration memos, network diagrams,  
and Pritunl login information, making future reference easy.

In the next article, I plan to cover actual operational usage,  
such as moving VMs into tenant networks and managing users.

## Links

- Previous article (Use Case Edition)  
  https://qiita.com/masa-555/items/0f58a8c8da93db0ffdeb

- Related discussions:
  - Reddit #1  
    https://www.reddit.com/r/Proxmox/comments/1p8s048/anyone_else_running_multiple_isolated_dev/
  - Reddit #2  
    https://www.reddit.com/r/Proxmox/comments/1psu4cl/followup_perproject_proxmox_gui_access_over_vpn/

- Official website  
  https://www.zelogx.com

- Download (GitHub repository)  
  https://github.com/zelogx/msl-setup
