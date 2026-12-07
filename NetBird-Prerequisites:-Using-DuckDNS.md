Preparation for using a free DuckDNS domain with the NetBird edition of MSL Setup. If you use your own domain, see [[NetBird Prerequisites: Using Your Own Domain]].

You need two things: a **subdomain** and a **token**.

## 1. Sign in to DuckDNS

Open [DuckDNS](https://www.duckdns.org/) and sign in with one of the accounts at the top right (Google, GitHub, etc.).

<img alt="01_duckdns_signin" src="https://github.com/user-attachments/assets/85e59c38-904e-4c34-8353-bc18fd515ba5" />

## 2. Create a subdomain

After signing in, enter any name in the **sub domain** field and click **add domain** (for example, `example` becomes `example.duckdns.org`).

You can leave the **current ip** field as it is. MSL Setup writes the addresses automatically every 5 minutes (IPv4 and IPv6 when you use IPv4 port forwarding; IPv6 only on DS-Lite). On DS-Lite, MSL Setup removes the IPv4 address.

MSL Setup also uses `admin.example.duckdns.org` for administrators, but you do not need to create it (and you cannot). DuckDNS returns the same address for every name under your subdomain (`*.example.duckdns.org`). This differs from using your own domain.

## 3. Copy the token

Copy the string shown in the **token** field after signing in.

<img alt="02_duckdns_token" src="https://github.com/user-attachments/assets/5c82c356-5970-4709-9723-cfccaa57af52" />

## 4. Enter them when running MSL Setup

While MSL Setup is running, enter the domain you created (e.g. `example.duckdns.org`) and the token.

What MSL Setup does:
- Updates the DuckDNS addresses automatically (IPv4 and IPv6 when you use IPv4 port forwarding; IPv6 only on DS-Lite)
- Obtains and renews the Let's Encrypt certificate (`example.duckdns.org` and `admin.example.duckdns.org`)

The token is stored inside the NetBird CT. It is not left in files, logs, or command lines on the host.

## Notes

- If you have not created the subdomain yet, or the token is wrong, DuckDNS returns an error (`KO`) and MSL Setup stops.
- Anyone who knows the token can change the addresses of all subdomains in your DuckDNS account. Do not share it.
- Do not use the subdomain for MSL Setup for anything else (such as updates from another device). It would conflict with MSL Setup's updates.

## If you regenerate the token

You can regenerate the token from the three lines at the top right of the DuckDNS page (next to the signed-in account).

The token is stored in two files in `/etc/msl-netbird/` inside the NetBird CT (both readable by root only). After regenerating, log in to the CT over SSH and use `sudo` to replace the token in **both** files. If you update only one, either the address updates or the certificate renewals will fail.

| File | Content | Used for |
|---|---|---|
| `/etc/msl-netbird/duckdns.token` | The token only | Automatic address updates |
| `/etc/msl-netbird/duckdns.ini` | `dns_duckdns_token=<token>` | Automatic certificate renewal |

No service restart is needed. The new token is used from the next run. To check right away, run the following in the CT and confirm that `OK` appears.

```
sudo systemctl start msl-duckdns-update.service
sudo journalctl -u msl-duckdns-update.service -n 5 --no-pager
```

If you set up the VPN server again, both files are rewritten with the token you enter at that time.
