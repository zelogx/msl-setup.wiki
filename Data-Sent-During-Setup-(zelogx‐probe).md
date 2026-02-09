# Data Sent During Setup (zelogx-probe)

This page explains what information is sent to the external verification server (zelogx-probe) during MSL Setup, and why.

## When Data Is Sent

- During the "port forwarding verification" step of `0201_createPritunlVM.sh`.
- Specifically when `pritunl_build_helper` verifies UDP port forwarding from inside the Pritunl VM.

## Data Sent

### 1) UDP Probe Request
Destination: external verification server (URL not disclosed)

- token: short-lived token issued by the server
- ports: list of UDP ports to verify
  - OpenVPN port list
  - WireGuard port list

### 2) Information Observed on the Server Side

- Source IP address (public IP of the client)
- Access timestamp
- HTTP access logs (standard web server access logs)

## Purpose and Handling

- The data is used **only** to verify UDP port forwarding.
- The data is kept **only** as access logs on the server and is not used for any other purpose.

## Notes

- No VM user data or Pritunl configuration is sent.
- No .env contents or confidential information are transmitted.
