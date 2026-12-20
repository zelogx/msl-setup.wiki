Preparation for using your own domain with the NetBird edition of MSL Setup. If you use free DuckDNS, see [[NetBird Prerequisites: Using DuckDNS]].

## What you need

- A hostname dedicated to NetBird (e.g. `netbird.example.com`). Do not use the domain itself (`example.com`). On administrator devices, every name under this hostname is resolved by NetBird's DNS, so using the whole domain would make other names unreachable. `admin.netbird.example.com` is also used for administrators.
- One of the following:
  - **auto**: The domain's DNS is managed by Cloudflare. Prepare an API token. MSL Setup takes care of the DNS records and the certificate.
  - **manual**: Any other case. You register the DNS records and provide the certificate yourself.
    - Certificate and key files (PEM, including the intermediate certificate), valid for both `<hostname>` and `admin.<hostname>`
    - You also renew the certificate yourself.

## Who writes the DNS records

| Mode | Connection | Records | Who writes them |
|---|---|---|---|
| auto | IPv4 port forwarding available | A for both names (router's public IPv4) | MSL Setup (creates them and fixes them every 5 minutes when the public IPv4 changes) |
| auto | DS-Lite, etc. | AAAA for both names (NetBird CT's IPv6) | MSL Setup (creates them and fixes them every 5 minutes when the CT's IPv6 changes) |
| manual | IPv4 port forwarding available | A for both names (router's public IPv4) | You (register before running MSL Setup; fix them yourself when the public IPv4 changes) |
| manual | DS-Lite, etc. | AAAA for both names (NetBird CT's IPv6) | You (register the IPv6 shown while MSL Setup runs; MSL Setup waits up to 10 minutes for the registration. Register again when you set up the VPN server again) |

Some records must not exist. With IPv4 port forwarding, do not keep AAAA records; on DS-Lite, do not keep A records. Stale records prevent some devices from connecting, so MSL Setup shows a warning.

With auto, once you have the token, there is no DNS record work for you.

## auto: Cloudflare API token

- Permission: **DNS Write** only (template "Edit zone DNS").
- Scope: Specified Domains, limited to the domain you use.
- You enter the token while MSL Setup runs. The token is stored inside the NetBird CT (readable by root only) and keeps being used to update the DNS records and renew the certificate. It is not left on the PVE host. Cloudflare shows the token only once when you create it, so copy it.
- See [[NetBird Prerequisites: Creating a Cloudflare API Token]] for how to create it (Cloudflare documentation: [Create API token](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/)).

With this token, MSL Setup writes the DNS records in the table above and obtains and renews the Let's Encrypt certificate (it temporarily creates and then deletes an `_acme-challenge` TXT record). It does not change any other Cloudflare settings.

## Notes

- If the same name has two or more records of the type MSL Setup writes (A or AAAA), MSL Setup cannot tell which one to use and stops with an error. Leave only one before running.
- With auto, if the same name has a CNAME record, MSL Setup shows a message and stops. Delete the CNAME before running.
- Do not turn on the proxy (orange cloud) for the records MSL Setup created. Connections would fail.
- Uninstalling does not delete the DNS records. Delete them yourself when you no longer need them.

## Manual: setting up the certificate

1. Put the certificate (PEM, including the intermediate certificates) and the private key (PEM, not encrypted) in files on the PVE host. Use one certificate valid for both `<hostname>` and `admin.<hostname>` (both names in the SAN, or `<hostname>` and `*.<hostname>`).
2. In `02_vpnSetup.sh`, answer `manual` to "Certificate [auto/manual]", then enter the paths of the certificate and key files.
3. MSL Setup checks that the key matches the certificate, that it is valid for both names and that it has not expired, then copies them to the NetBird CT. If a check fails, the reason is shown and you enter the paths again (nothing has been changed at that point). A warning is shown if the certificate expires soon or does not include the intermediate certificates.
- The paths are not saved. When you run `02_vpnSetup.sh` again, enter them again (give the files of the current certificate).

## Manual: renewing the certificate

- Replace the certificate and key with new ones before it expires. The expiry date and the steps (commands) are in the notes of the NetBird CT in the Proxmox GUI.
- When fewer than 20 days are left, the daily check (`mslnb check`, `mslnb status`) shows a warning.
