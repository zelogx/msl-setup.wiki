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

**Account API tokens** を選び、**Create token** を押します。

<!-- 画像: 02_cloudflare_account_api_token.png -->

## 2. テンプレート「Edit zone DNS」を選ぶ

**Token name** は、用途の分かる名前に変えておくと後で管理しやすくなります（例 `msl-netbird`）。

**Permission policies** の **View all templates** を押します。

<!-- 画像: 03_cloudflare_create_api_token0.png -->

**Edit zone DNS**（1 permission）を選びます。

<!-- 画像: 03_cloudflare_create_api_token0_select_template.png -->

## 3. 対象のドメインを絞る

**Edit policy** で、次のように設定します。

- 左の欄: **Specified Domains**
- 右の欄: MSL Setup で使うドメイン（例 `zelogx.com`）
- **DNS & Zones** の **DNS** で、**Edit** にだけチェックが入っていること（テンプレートで設定済みです）

ほかの権限は追加しないでください。

<!-- 画像: 03_cloudflare_create_api_token0_specific_domain.png -->

## 4. 有効期限などを確かめて、Review token を押す

- **Permission policies** に「`<ドメイン>` in ... Account」「DNS Write」と表示されていることを確かめます。
- **Token expiration** は **No expiration** を選びます。
  - MSL Setup はこのトークンを、証明書の自動更新と DNS レコードの自動更新に使い続けます。有効期限を付けると、期限が切れたときにこれらが止まります。
- **Client IP address filtering** は、使わなくてかまいません。
  - 使う場合は、NetBird CT がインターネットに出るときのアドレス（IPv4 ではルーターの公開 IPv4、IPv6 では CT のアドレスを含むプレフィックス）を許可してください。
  - 公開 IPv4 や IPv6 のプレフィックスが変わる回線では、変わった時点でトークンが使えなくなり、DNS レコードの自動更新も止まります。アドレスが変わったときにこそ更新が必要になるので、アドレスが固定でない回線ではおすすめしません。

**Review token** を押します。

<!-- 画像: 04_cloudflare_create_api_token1.png -->

## 5. Create token を押す

内容を確かめて、**Create token** を押します。

<!-- 画像: 05_cloudflare_create_api_token_review.png -->

## 6. トークンを控える

表示されたトークン（`cfat_` で始まる文字列）をコピーして控えます。**この画面を閉じると、トークンは二度と表示されません。** 控え忘れた場合は、トークンを作り直してください。

控えたら **Done** を押します。

<!-- 画像: 06_cloudflare_copy_token.png -->

控えたトークンは、MSL Setup の実行中に入力します。自動更新に使うため、トークンは NetBird CT の中に保存されます（Proxmox ホスト側の MSL Setup の設定には保存されません）。トークンは他人に見せないでください。
