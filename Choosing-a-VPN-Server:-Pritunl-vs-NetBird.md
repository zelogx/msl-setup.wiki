The VPN server that MSL Setup deploys in Phase 2 (`02_vpnSetup.sh`) is chosen in `00_configNetwork.sh`: Pritunl or NetBird. To change it later, uninstall with `./99_uninstall.sh` and choose again with `./00_configNetwork.sh`.

The "Choosing a VPN server" table in the README is a summary of this page.

## Comparison

| Item | Pritunl | NetBird |
|---|---|---|
| Connection type | VPN (OpenVPN / WireGuard) | ZTNA (WireGuard-based) |
| Server | VM (Pritunl VM) | CT (NetBird CT) |
| User authentication and management | Profile distribution, MFA | Accounts and invitations |
| Administrator access | Not configured by MSL Setup (if needed, add an administrator server and organization in Pritunl yourself) | Configured automatically by MSL Setup (by default: MainLAN and all PJ networks) |
| Management UI exposure | Not exposed. However, WireGuard connections require exposing the web console to the internet (OpenVPN works without exposing it) | The management API and the administrator dashboard (`admin.<domain>`) are not exposed (NetBird's Private Management Plane setup). Only the pages needed to accept invitations and sign in are reachable from outside |
| Client | OpenVPN / WireGuard client | NetBird app |
| Ports forwarded on the router | UDP × number of PJs × 2 (16 for 8 PJs) | 1 TCP + 1 UDP (default 20051) |
| Static route on the router | Two: `PJALL_CIDR` and `VPN_POOL` (shown at the end of `01_networkSetup.sh`) | Only one, to all PJs (PJALL_CIDR) |
| Connections without IPv4 port forwarding (DS-Lite, etc.) | Not supported | Works over IPv6 (allow IPv6 traffic on the router; clients need IPv6 too) |
| Domain | Not needed | **Required** (DuckDNS (free) or your own domain) |
| Certificate | Not needed | Obtained from Let's Encrypt and renewed automatically by MSL Setup (with DuckDNS / Cloudflare DNS). You can also use your own certificate, but you renew it yourself |
| Preparation before running MSL Setup | Router settings | Router settings, domain, token or certificate, owner's email address |
| When the VPN server is set up again | The VM is recreated; users and profiles must be created again | The CT is recreated, and users and peers are deleted. The CT's IPv6 address also changes, so clients must register again (unless you back up and restore yourself) |

## Pritunl strengths

- No preparation such as a domain or certificate is needed; you can start with just the router settings.
- Users are managed in organizations (orgs) per PJ, so the GUI makes it easy to see who can access which PJ.
- You can distribute and manage profiles with MFA.
- Suited to cases where you want minimal preparation and a quick setup.

## NetBird strengths

- Connects as ZTNA (Zero Trust Network Access). Users sign in with their own accounts.
- Users can reach only the PJ networks they are allowed. By default, access is granted per PJ network. To allow only specific servers or ports, add policies in the NetBird dashboard.
- Administrator access is configured automatically by MSL Setup. By default, administrators can reach MainLAN and all PJ networks. Administrator traffic is NATed by the NetBird CT, so networks beyond MainLAN are also reachable if they have a return route to MainLAN.
- The management API and the administrator dashboard (`admin.<domain>`) are not exposed to the internet (NetBird's Private Management Plane setup). Only the pages users need to accept an invitation and sign in are reachable from outside. Administration is possible from inside MainLAN, or from outside after connecting to NetBird as an administrator.
- The default posture check is used only to keep users inside MainLAN from connecting through WireGuard. To restrict connections by OS version and so on, add posture checks in the NetBird dashboard.
- Once the client is set up, the app manages the connection automatically.
- Only one TCP and one UDP port are opened on the router. The number of ports stays the same as PJs increase.
- Works over IPv6 on connections without IPv4 port forwarding, such as DS-Lite (clients need IPv6 too).
- Operating procedures (first steps, inviting users, updates, backups) are in the NetBird CT's notes.
- However, a domain is required, and there is more to prepare before running MSL Setup than with Pritunl.

## Which to choose

- No IPv4 port forwarding on your connection (DS-Lite, etc.), or few ports can be forwarded on your router → NetBird
- You also want administrator access to MainLAN and all PJs from outside, set up for you → NetBird
- You want WireGuard without exposing the management API to the internet → NetBird
- You do not want to prepare a domain, want OpenVPN, or want to manage users with MFA-protected profile distribution → Pritunl

## Preparing for NetBird

If you choose NetBird, complete one of the following before running MSL Setup:

- [[NetBird Prerequisites: Using DuckDNS]]
- [[NetBird Prerequisites: Using Your Own Domain]] (with Cloudflare, also [[NetBird Prerequisites: Creating a Cloudflare API Token]])
