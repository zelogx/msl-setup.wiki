# NetBird Prerequisites (Domain and Certificate)

Self-hosting NetBird requires a domain name.
Choose one of the three methods below that fits your situation.
Finish the preparation before running `02_vpnSetup.sh`.

| Your situation | Method | What to prepare | Server certificate |
|---|---|---|---|
| You do not have a domain | A. DuckDNS (free) | A DuckDNS subdomain and its token | Issued and renewed automatically by MSL Setup |
| Your own domain is managed at Cloudflare (including a domain you are about to register at Cloudflare) | B. Cloudflare | A Cloudflare API token that can edit DNS | Issued and renewed automatically by MSL Setup |
| Your own domain is managed elsewhere | C. Manual | Two DNS records and a server certificate | Obtained and renewed by you |

## A. Using DuckDNS (if you do not have a domain)

Get a subdomain at DuckDNS, a free dynamic DNS service,
and give the subdomain and its token to MSL Setup.
MSL Setup sets up the names and obtains and renews the server certificate.

| Purpose | FQDN |
|---|---|
| NetBird connection endpoint | `<subdomain>.duckdns.org` |
| NetBird admin dashboard | `admin.<subdomain>.duckdns.org` |

Before you start, sign up at DuckDNS, create the subdomain, and note your token.
Steps: [English](https://github.com/zelogx/msl-setup/wiki/NetBird-Prerequisites:-Using-DuckDNS) / [日本語](https://github.com/zelogx/msl-setup/wiki/NetBird-%E7%89%88%E3%81%AE%E6%BA%96%E5%82%99:-DuckDNS-%E3%82%92%E4%BD%BF%E3%81%86%E5%A0%B4%E5%90%88)

## B. Using Cloudflare (if your own domain is managed at Cloudflare)

Prepare a Cloudflare API token that can edit DNS.
When you enter a name for NetBird during the setup (for example `netbird.example.com`),
MSL Setup registers the DNS records at Cloudflare, and obtains and renews the server certificate with Let's Encrypt.

| Purpose | FQDN |
|---|---|
| NetBird connection endpoint | `<the name you enter>` (for example `netbird.example.com`) |
| NetBird admin dashboard | `admin.<the name you enter>` (for example `admin.netbird.example.com`) |

Notes:

- Use a name only for NetBird (for example `netbird.example.com`), not the domain itself (for example `example.com`).
- MSL Setup creates the records as "DNS only". The proxy (orange cloud) cannot be used.
- If either name has a CNAME, or more than one record of the same type (A or AAAA), MSL Setup stops without changing anything. Delete the records you do not need and run it again.
- After registering them, MSL Setup checks and corrects the records every 5 minutes. Do not change them yourself.

Creating the API token: [English](https://github.com/zelogx/msl-setup/wiki/NetBird-Prerequisites:-Creating-a-Cloudflare-API-Token) / [日本語](https://github.com/zelogx/msl-setup/wiki/NetBird-%E7%89%88%E3%81%AE%E6%BA%96%E5%82%99:-Cloudflare-API-%E3%83%88%E3%83%BC%E3%82%AF%E3%83%B3%E3%81%AE%E4%BD%9C%E3%82%8A%E6%96%B9)

## C. Manual setup (if your own domain is managed elsewhere)

Register the two FQDNs below at your DNS service yourself,
and obtain a server certificate valid for both of them.
You also renew the certificate yourself (replace it before it expires).

| Purpose | FQDN |
|---|---|
| NetBird connection endpoint | `<your domain name>` (for example `netbird.example.com`) |
| NetBird admin dashboard | `admin.<your domain name>` (for example `admin.netbird.example.com`) |

When to register the DNS records depends on your line (set the records to "DNS only" if your DNS service has a proxy):

| Line | Records | When |
|---|---|---|
| Incoming IPv4 (port forwarding on the router is possible) | A for both names = the public IPv4 of the router (no AAAA) | Before running `02_vpnSetup.sh` |
| DS-Lite etc. (no IPv4 port forwarding) | AAAA for both names = the IPv6 of the NetBird CT (no A) | During `02_vpnSetup.sh`: the address is shown after the CT is created, and the script waits up to 10 minutes for the records |

- If your public IPv4 changes, update the records yourself.
- With DS-Lite, running `02_vpnSetup.sh` again changes the IPv6 of the CT. Register the records again with the address shown.

Put the server certificate and its private key in files on the PVE host, and give their paths when `02_vpnSetup.sh` asks for them.

- One certificate valid for both names (both names in the SAN, or the domain and the wildcard `*.<your domain name>`)
- The certificate in PEM format, including the intermediate certificates
- The private key in PEM format, not encrypted
- Not expired

For details, see the manual method in the wiki: [English](https://github.com/zelogx/msl-setup/wiki/NetBird-Prerequisites:-Using-Your-Own-Domain) / [日本語](https://github.com/zelogx/msl-setup/wiki/NetBird-%E7%89%88%E3%81%AE%E6%BA%96%E5%82%99:-%E7%8B%AC%E8%87%AA%E3%83%89%E3%83%A1%E3%82%A4%E3%83%B3%E3%82%92%E4%BD%BF%E3%81%86%E5%A0%B4%E5%90%88)
