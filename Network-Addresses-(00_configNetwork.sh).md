The network addresses decided in `00_configNetwork.sh`, and what each item means. Items that differ between the Pritunl edition and the NetBird edition are described separately.

MSL Setup proposes the network addresses automatically, so you do not need to design all of the values below in advance.
However, it cannot detect every network already used in your environment, so make sure that the proposed addresses do not overlap with existing networks. If needed, adjust them in the CUSTOM mode of `00_configNetwork.sh`.

`00_configNetwork.sh` has two modes:
- **AUTO**: you choose only the VPN server type, the number of projects (e) and the ports (i). The other values are proposed automatically, avoiding the existing networks that were detected.
- **CUSTOM**: you can also edit (c), (d), (f), (g), (j) and (k). The vpndmzvn gateway and (h) are calculated from (c).

Values that do not fit (overlaps with existing networks or with each other, networks too small for the number of projects, and so on) are rejected when you enter them. The screen also shows how many VMs and VPN clients each project can have.

After `01_networkSetup.sh` has been run, `00_configNetwork.sh` opens in a read-only mode that shows the applied settings. To change them, uninstall with `./99_uninstall.sh` and run `00_configNetwork.sh` again. The same applies to changing the VPN server type.

The values in the figure below are examples (the figure shows the Pritunl edition).

![Zelogx MSL Setup Network Overview](https://github.com/zelogx/msl-setup/raw/main/docs/assets/zelogx-MSL-Setup-withID.svg)

## (a) MainLAN (existing vmbr0) (e.g. `192.168.77.0/24`, GW `.254`)
- The network address of the main LAN of your company or home lab.
- It probably has smart speakers, TVs, game consoles, PCs and phones of employees or family, and lab VMs (web servers, Nextcloud, Samba, a personal VPN, DNS, and so on). The VMs of each project are fully isolated from it by the PVE firewall and the vnets.
- The MainLAN-side IP of the VPN server (g) must be in this range.
- Most Internet routers can forward ports only to their LAN-side addresses, so connect the Proxmox VE host to the LAN directly under the router.

## (b) MainLAN IP of the Proxmox VE host (e.g. `192.168.77.7`)
- The destination of the static route on the Internet router (detected automatically; shown only). In a cluster with a VIP, the VIP is the destination.

## (c) vpndmzvn (new) (e.g. `192.168.80.0/24`, GW `192.168.80.254`)
- The transit network that VPN users go through, via the VPN server, to the network of each project.
- At least a /30 is needed.
- The gateway is the last host address (`.254` for a /24) and the vpndmzvn-side IP of the VPN server (h) is the first host address (`.1`). Both are calculated from this network.

## (d) Addresses given to VPN users (VPN pool) (e.g. `192.168.84.0/23` for 8 projects)
- **Pritunl edition**: split in half for OpenVPN and WireGuard (e.g. `192.168.84.0/24` and `192.168.85.0/24`), and each half is divided by the number of projects.
  - AUTO gives each project a `/27` for OpenVPN and another for WireGuard: up to 29 clients each. The whole pool is `/25`, `/24`, `/23` or `/22` for 2, 4, 8 or 16 projects.
  - In CUSTOM, the pool of each project must be `/29` or larger (5 clients). For offshore or distributed development, take a larger one.
- **NetBird edition**: not split. The whole pool is the NetBird network (the range of addresses given to devices), shared by the administrators and the users of every tenant. The proposed and minimum sizes are the same as in the Pritunl edition.

## (e) Number of projects (isolated development segments to create) (e.g. `8`)
- Choose 2, 4, 8 or 16.
- With 8 projects, the project IDs are 01–08 and the segments are `vnetpj01` to `vnetpj08`.

## (f) Network address of the projects (vnetpjNN) (new) (e.g. `172.16.16.0/21` for 8 projects)
- The segments of the projects. This range is divided equally by the number of projects.
- AUTO gives each project a `/24`: the whole range is `/23`, `/22`, `/21` or `/20` for 2, 4, 8 or 16 projects. In CUSTOM, each project needs `/29` or larger.
- Example: dividing `172.16.16.0/21` into 8 gives `vnetpj01` = `172.16.16.0/24` (GW `172.16.16.254`), `vnetpj02` = `172.16.17.0/24` (GW `172.16.17.254`), …, `vnetpj08` = `172.16.23.0/24` (GW `172.16.23.254`).
- The gateway of each project is the last host address of its network (`.254` for a /24).
- VMs in the same project can talk to each other freely.
- The firewall of these VMs is controlled by Datacenter-level rules (traffic within the same project is allowed; traffic to other private networks is blocked).
- The Pritunl edition creates a Pritunl server and organization for each project. The NetBird edition creates a user group (`MSL tenant-NN-users`) and access to its network for each project.

## (g) MainLAN-side IP of the VPN server (e.g. `192.168.77.10`)
- The MainLAN-side address of the Pritunl VM (Pritunl edition) or of the NetBird CT (NetBird edition). It is the destination of the port forwarding on the Internet router.
- The first free host address in the MainLAN (not the Proxmox VE host, the gateway, or an address found in use) is proposed.
- The proposed address is only checked to be unused at that moment (ARP and ping). Use an address outside the DHCP range of your router, or reserve it on the router so that DHCP does not hand it out.
- If needed, you can choose another address in CUSTOM.

## (h) vpndmzvn-side IP of the VPN server (e.g. `192.168.80.1`)
- The address of the VPN server in vpndmzvn (c). VPN users go through it to the network of each project.
- The first host address of (c) is used (calculated, not entered).

## (i) Ports
- **Pritunl edition**: number of projects × 2 UDP ports (OpenVPN and WireGuard) (e.g. with 8 projects: OpenVPN `11856-11863` and WireGuard `15952-15959`, 16 ports). You choose the start port of OpenVPN and of WireGuard; the ports follow consecutively.
  - 1024–65535. The OpenVPN and WireGuard ranges must not overlap. If changing (e) makes them overlap, the WireGuard ports are moved right after the OpenVPN range.
- **NetBird edition**: one TCP port and one UDP port (both `20051` by default; the same number is fine). More projects do not need more ports.
  - 1024–65535.

> **Note:** Some routers limit the number of port-forwarding entries (32 on a Buffalo router). With the Pritunl edition, keep this limit in mind when you choose (e).
> If you use IPoE with ND proxy, MAP-E, DS-Lite and so on, the ports you can use may be limited: check in advance. On a line without IPv4 port forwarding (such as DS-Lite), the NetBird edition can be used over IPv6 (clients need IPv6 too).

## (j) DNS servers (e.g. `192.168.77.254`, `1.1.1.1`)
- The DNS servers of the VPN server (the Pritunl VM or the NetBird CT). When a DNS server has a private IP address, the project VMs are allowed to reach it (TCP/UDP 53).
- The second one can be left empty.

## (k) DNS server for VPN users (e.g. `1.1.1.1`)
- Given to VPN users by the Pritunl servers (Pritunl edition) or by the NetBird nameserver group `MSL DNS` (NetBird edition).
- Only public IP addresses can be entered at this time. If you need a private one, set it in the VPN server (the server settings of Pritunl, or DNS in the NetBird dashboard).
