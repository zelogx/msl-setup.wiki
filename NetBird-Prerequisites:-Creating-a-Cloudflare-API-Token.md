How to create the API token used by the NetBird edition of MSL Setup when your own domain's DNS is managed by Cloudflare (auto). For the overall flow, see [[NetBird Prerequisites: Using Your Own Domain]].

The Cloudflare dashboard changes from time to time. If the screens differ from the steps below, see Cloudflare's documentation, [Create API token](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/). In the end, you need a token like this:

| Item | Setting |
|---|---|
| Permission | DNS Write only (template "Edit zone DNS") |
| Scope | Specified Domains, limited to the domain you use |
| Expiration | No expiration (see the note below) |

## 1. Open Account API tokens

In the Cloudflare dashboard, select **Settings** at the bottom of the left menu.

<img width="2187" alt="01_cloudflare_settings" src="https://github.com/user-attachments/assets/94485b6f-abd7-4a1c-b384-1f14c54af43f" />

Select **Account API tokens** and click **Create token**.

<img width="2187" alt="02_cloudflare_account_api_token" src="https://github.com/user-attachments/assets/88fe3760-fff6-43e6-b47f-6d9c906fbd67" />

## 2. Select the "Edit zone DNS" template

Changing **Token name** to something that shows its purpose (e.g. `msl-netbird`) makes it easier to manage later.

Under **Permission policies**, click **View all templates**.

<img width="2361" alt="03_cloudflare_create_api_token0" src="https://github.com/user-attachments/assets/23f94f67-bb38-4192-80ec-e8c0f295788b" />

Select **Edit zone DNS** (1 permission).

<img width="2361" alt="03_cloudflare_create_api_token0_select_template" src="https://github.com/user-attachments/assets/adc1c7de-9f0a-4d9d-9e3a-53e8dfcbb258" />

## 3. Limit the token to your domain

In **Edit policy**, set the following:

- Left field: **Specified Domains**
- Right field: the domain you use with MSL Setup (e.g. `zelogx.com`)
- Under **DNS & Zones**, **DNS** has only **Edit** checked (already set by the template)

Do not add any other permissions.

<img width="2361" alt="03_cloudflare_create_api_token0_specific_domain" src="https://github.com/user-attachments/assets/faa24571-0673-4b6c-93fe-936e40526dd7" />

## 4. Check the expiration and other settings, then click Review token

- Confirm that **Permission policies** shows "`<domain>` in ... Account" and "DNS Write".
- For **Token expiration**, select **No expiration**.
  - MSL Setup keeps using this token to renew the certificate and update the DNS records. With an expiration date, these stop when the token expires.
- **Client IP address filtering** is optional.
  - With it, a leaked token cannot be used from addresses you have not allowed.
  - If you use it, allow the addresses the NetBird CT uses to reach the internet: the router's public IPv4 for IPv4, and a prefix (e.g. `/64`) rather than a single address for IPv6. The CT's IPv6 address changes each time you set up the VPN server again.
  - If your public IPv4 or IPv6 prefix moves outside the allowed addresses, the token stops working, and so do the automatic DNS record updates and certificate renewals. In that case, update the allowed addresses of the token in Cloudflare, or create a new token (see "If you recreate the token" below).

Click **Review token**.

<img width="2361" alt="04_cloudflare_create_api_token1" src="https://github.com/user-attachments/assets/d3cdc391-fb23-44e1-b0bf-8e4e593c2b25" />

## 5. Click Create token

Check the details and click **Create token**.

<img width="2361" alt="05_cloudflare_create_api_token_review" src="https://github.com/user-attachments/assets/444fc4a2-6318-42d6-a25f-665ac690a75a" />

## 6. Copy the token

Copy the token shown (a string starting with `cfat_`). **Once you close this screen, the token is never shown again.** If you did not copy it, create a new token.

After copying it, click **Done**.

<img width="879" alt="06_cloudflare_copy_token" src="https://github.com/user-attachments/assets/1b7cfa28-bcae-4371-bb2e-97dbb259de37" />

You enter the token while MSL Setup runs. The token is stored inside the NetBird CT and is not left in files, logs, or command lines on the host. Do not share the token.

## If you recreate the token

If the token may have leaked, open the list in Cloudflare's Account API tokens and use the token's **…** menu to do one of the following:

- **Roll**: Keeps the settings (permissions, scope, IP filtering) and issues a new token value. The old value stops working immediately.
- Recreate: After creating a new token, **Delete** the old one. Otherwise the old token keeps working.

The token is stored in `/etc/msl-netbird/cloudflare.ini` inside the NetBird CT (readable by root only). It contains one line:

```
dns_cloudflare_api_token = <token>
```

Log in to the CT over SSH and use `sudo` to replace the value with the new token. The automatic DNS record updates and certificate renewals use the new token from their next run. No service restart is needed.

To check right away, run the following in the CT:

```
sudo systemctl start msl-cloudflare-dns.service
sudo journalctl -u msl-cloudflare-dns.service -n 5 --no-pager
```

If two lines starting with `OK` appear (for `<hostname>` and `admin.<hostname>`), the new token can read and write the DNS records. If it fails, a line starting with `ERROR:` shows the error returned by Cloudflare.

This command checks only the DNS record updates. To check certificate renewal as well, run the following (it uses Let's Encrypt's staging environment, so it does not count against the production rate limits):

```
sudo /opt/msl-certbot/bin/certbot renew --dry-run
```

If you set up the VPN server again, the file is rewritten with the token you enter at that time.
