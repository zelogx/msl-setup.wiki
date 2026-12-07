MSL Setup の NetBird 版で、独自ドメインの DNS を Cloudflare で管理している場合（auto）に使う API トークンの作り方です。全体の流れは [[NetBird 版の準備: 独自ドメインを使う場合]] を参照してください。

Cloudflare の画面は変わることがあります。画面が下の説明と違うときは、Cloudflare の公式ドキュメント [Create API token](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/) を参照してください。最終的に、次の内容のトークンができていれば大丈夫です。

| 項目 | 設定 |
|---|---|
| 権限 | DNS Write（テンプレート「Edit zone DNS」）だけ |
| 対象 | Specified Domains で、使うドメインだけ |
| 有効期限 | No expiration（下記の注意を参照） |

## 1. Account API tokens を開く

Cloudflare のダッシュボードの左側のメニューの下にある **Settings** を選びます。

<!-- 画像: 01_cloudflare_settings.png -->
<img width="2187" alt="01_cloudflare_settings" src="https://github.com/user-attachments/assets/94485b6f-abd7-4a1c-b384-1f14c54af43f" />

**Account API tokens** を選び、**Create token** を押します。

<!-- 画像: 02_cloudflare_account_api_token.png -->
<img width="2187" alt="02_cloudflare_account_api_token" src="https://github.com/user-attachments/assets/88fe3760-fff6-43e6-b47f-6d9c906fbd67" />

## 2. テンプレート「Edit zone DNS」を選ぶ

**Token name** は、用途の分かる名前に変えておくと後で管理しやすくなります（例 `msl-netbird`）。

**Permission policies** の **View all templates** を押します。

<!-- 画像: 03_cloudflare_create_api_token0.png -->
<img width="2361" alt="03_cloudflare_create_api_token0" src="https://github.com/user-attachments/assets/23f94f67-bb38-4192-80ec-e8c0f295788b" />

**Edit zone DNS**（1 permission）を選びます。

<!-- 画像: 03_cloudflare_create_api_token0_select_template.png -->
<img width="2361" alt="03_cloudflare_create_api_token0_select_template" src="https://github.com/user-attachments/assets/adc1c7de-9f0a-4d9d-9e3a-53e8dfcbb258" />

## 3. 対象のドメインを絞る

**Edit policy** で、次のように設定します。

- 左の欄: **Specified Domains**
- 右の欄: MSL Setup で使うドメイン（例 `zelogx.com`）
- **DNS & Zones** の **DNS** で、**Edit** にだけチェックが入っていること（テンプレートで設定済みです）

ほかの権限は追加しないでください。

<!-- 画像: 03_cloudflare_create_api_token0_specific_domain.png -->
<img width="2361" alt="03_cloudflare_create_api_token0_specific_domain" src="https://github.com/user-attachments/assets/faa24571-0673-4b6c-93fe-936e40526dd7" />

## 4. 有効期限などを確かめて、Review token を押す

- **Permission policies** に「`<ドメイン>` in ... Account」「DNS Write」と表示されていることを確かめます。
- **Token expiration** は **No expiration** を選びます。
  - MSL Setup はこのトークンを、証明書の自動更新と DNS レコードの自動更新に使い続けます。有効期限を付けると、期限が切れたときにこれらが止まります。
- **Client IP address filtering** は、使っても使わなくてもかまいません。
  - 使うと、トークンが漏れたときに、許可したアドレス以外からは使えなくなります。
  - 使う場合は、NetBird CT がインターネットに出るときのアドレスを許可してください。IPv4 ではルーターの公開 IPv4 を、IPv6 では 1 つのアドレスではなくプレフィックス（例 `/64`）を許可します。CT の IPv6 アドレスは、VPN サーバーをセットアップし直すたびに変わるためです。
  - 公開 IPv4 や IPv6 のプレフィックスが許可したアドレスから変わると、トークンが使えなくなり、DNS レコードと証明書の自動更新が止まります。その場合は、Cloudflare でトークンの許可するアドレスを直すか、トークンを作り直してください（下の「トークンを作り直したとき」を参照）。

**Review token** を押します。

<!-- 画像: 04_cloudflare_create_api_token1.png -->
<img width="2361" alt="04_cloudflare_create_api_token1" src="https://github.com/user-attachments/assets/d3cdc391-fb23-44e1-b0bf-8e4e593c2b25" />

## 5. Create token を押す

内容を確かめて、**Create token** を押します。

<!-- 画像: 05_cloudflare_create_api_token_review.png -->
<img width="2361" alt="05_cloudflare_create_api_token_review" src="https://github.com/user-attachments/assets/444fc4a2-6318-42d6-a25f-665ac690a75a" />

## 6. トークンを控える

表示されたトークン（`cfat_` で始まる文字列）をコピーして控えます。**この画面を閉じると、トークンは二度と表示されません。** 控え忘れた場合は、トークンを作り直してください。

控えたら **Done** を押します。

<!-- 画像: 06_cloudflare_copy_token.png -->
<img width="879" alt="06_cloudflare_copy_token" src="https://github.com/user-attachments/assets/1b7cfa28-bcae-4371-bb2e-97dbb259de37" />

控えたトークンは、MSL Setup の実行中に入力します。トークンは NetBird CT の中に保存され、ホストのファイル、ログ、コマンドラインには残りません。トークンは他人に見せないでください。

## トークンを作り直したとき

トークンが漏れたかもしれない場合などは、Cloudflare の Account API tokens の一覧で、トークンの **…** から次のどちらかを行います。

- **Roll**: 設定（権限、対象、IP の制限）をそのままに、トークンの値だけを新しくします。古い値はすぐに使えなくなります。
- 作り直す: 新しいトークンを作った後、古いトークンを **Delete** で削除してください。削除しないと、古いトークンも使えるままになります。

トークンは、NetBird CT の `/etc/msl-netbird/cloudflare.ini` に保存されています（root だけが読めます）。中身は次の 1 行です。

```
dns_cloudflare_api_token = <トークン>
```

CT に SSH でログインし、`sudo` でこのファイルの値を新しいトークンに書き換えてください。DNS レコードの自動更新と証明書の自動更新は、次の実行から新しいトークンを使います。サービスの再起動は要りません。

すぐに確かめたい場合は、CT の中で次を実行します。

```
sudo systemctl start msl-cloudflare-dns.service
sudo journalctl -u msl-cloudflare-dns.service -n 5 --no-pager
```

`OK` で始まる行が 2 つ（`<ホスト名>` と `admin.<ホスト名>`）出れば、新しいトークンで DNS レコードを読み書きできています。失敗した場合は、`ERROR:` で始まる行に Cloudflare が返したエラーが出ます。

このコマンドで確かめられるのは、DNS レコードの更新だけです。証明書の更新も確かめる場合は、次を実行します（Let's Encrypt の試験用の環境を使うので、本番の発行回数は減りません）。

```
sudo /opt/msl-certbot/bin/certbot renew --dry-run
```

VPN サーバーをセットアップし直した場合は、そのときに入力したトークンで書き直されます。
