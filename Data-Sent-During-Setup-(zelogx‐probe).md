This page explains what information is sent to the external verification server (zelogx-probe) during MSL Setup, and why.

## When Data Is Sent

- During the "port forwarding verification" step of `0201_createPritunlVM.sh`.
- Specifically when `pritunl_build_helper` verifies UDP port forwarding from inside the Pritunl VM.
- When NetBird is chosen as the VPN server: when `02_vpnSetup.sh` runs `msl_probe.py` in the NetBird CT to verify the TCP and UDP port forwarding.

## Data Sent

### 1) UDP Probe Request
Destination: external verification server (URL not disclosed)

- token: short-lived token issued by the server
- ports: list of UDP ports to verify
  - OpenVPN port list
  - WireGuard port list

### 2) Token Request (NetBird)
Destination: same as above

- Only a fixed string (`ZELOGX`) is sent
- The response contains a short-lived token and **the source IP address seen by the server (the public IP)**. MSL Setup uses this public IP only in the messages and the log of the check (not for the DNS records)
- The token is bound to the source IP address and expires within seconds; a new one is requested for each check

### 3) TCP / UDP Probe Requests (NetBird)
Destination: same as above

- token: the short-lived token of 2)
- TCP: port (`NB_TCP_PORT`, one port). The server connects to that port of the source IP address, sends a fixed string and closes the connection
- UDP: ports (`NB_UDP_PORT`, one port). The server sends a fixed string three times
- No domain name (DuckDNS or your own domain) and no DuckDNS / Cloudflare token is sent

### 4) Information Observed on the Server Side

- Source IP address (public IP of the client)
- Access timestamp
- HTTP access logs (standard web server access logs)

## Purpose and Handling

- The data is used **only** to verify port forwarding (Pritunl: UDP, NetBird: TCP and UDP).
- The data is kept **only** as access logs on the server and is not used for any other purpose.

## Notes

- No VM user data or Pritunl configuration is sent.
- No .env contents or confidential information are transmitted.
