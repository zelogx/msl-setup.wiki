MSL Setup の NetBird 版で、DuckDNS（無料）のドメインを使う場合の準備です。独自ドメインを使う場合は [[NetBird 版の準備: 独自ドメインを使う場合]] を参照してください。

用意するのは、**サブドメイン**と**トークン**の 2 つです。

## 1. DuckDNS にログインする

[DuckDNS](https://www.duckdns.org/) を開き、画面の右上のいずれかのアカウント（Google、GitHub など）でログインします。

<!-- 画像: 01_duckdns_signin.png -->
<img alt="01_duckdns_signin" src="https://github.com/user-attachments/assets/85e59c38-904e-4c34-8353-bc18fd515ba5" />

## 2. サブドメインを作る

ログイン後の画面の **sub domain** の欄に好きな名前を入れて、**add domain** を押します（例 `example` と入れると `example.duckdns.org` になります）。

**current ip** の欄は、そのままでかまいません。MSL Setup が、アドレスを 5 分ごとに自動で書き込みます（IPv4 のポートフォワードを使う場合は IPv4 と IPv6、DS-Lite の場合は IPv6 だけ）。DS-Lite の場合、IPv4 のアドレスは MSL Setup が消します。

管理者用の `admin.example.duckdns.org` も MSL Setup が使いますが、別に作る必要はありません（作ることもできません）。DuckDNS は、サブドメインの下の名前（`*.example.duckdns.org`）すべてに同じアドレスを返すためです。この点は独自ドメインと違います。

## 3. トークンを控える

ログイン後の画面の **token** の欄に表示されている文字列を控えます。

<!-- 画像: 02_duckdns_token.png -->
<img alt="02_duckdns_token" src="https://github.com/user-attachments/assets/5c82c356-5970-4709-9723-cfccaa57af52" />

## 4. MSL Setup の実行時に入力する

MSL Setup の実行中に、作ったドメイン（例 `example.duckdns.org`）と、控えたトークンを入力します。

MSL Setup が行うこと:
- DuckDNS のアドレスの自動更新（IPv4 のポートフォワードを使う場合は IPv4 と IPv6、DS-Lite の場合は IPv6 だけ）
- Let's Encrypt の証明書（`example.duckdns.org` と `admin.example.duckdns.org`）の取得と自動更新

トークンは NetBird CT の中に保存され、ホストのファイル、ログ、コマンドラインには残りません。

## 注意

- サブドメインを作る前や、トークンが違う場合は、DuckDNS がエラー（`KO`）を返し、MSL Setup は止まります。
- トークンを知っている人は、あなたの DuckDNS のすべてのサブドメインのアドレスを書き換えられます。他人に見せないでください。
- MSL Setup で使うサブドメインを、ほかの用途（別の機器からの更新など）に使わないでください。MSL Setup の更新と食い違います。

## トークンを作り直したとき

DuckDNS の画面の右上（ログイン中のアカウントの横）にある三本線から、トークンを作り直せます。

トークンは、NetBird CT の `/etc/msl-netbird/` の 2 つのファイルに保存されています（どちらも root だけが読めます）。作り直したときは、CT に SSH でログインし、`sudo` で**両方**を新しいトークンに書き換えてください。片方だけを直すと、アドレスの更新か証明書の更新のどちらかが失敗します。

| ファイル | 中身 | 使われるところ |
|---|---|---|
| `/etc/msl-netbird/duckdns.token` | トークンだけ | アドレスの自動更新 |
| `/etc/msl-netbird/duckdns.ini` | `dns_duckdns_token=<トークン>` | 証明書の自動更新 |

サービスの再起動は要りません。次の実行から新しいトークンが使われます。すぐに確かめたい場合は、CT の中で次を実行し、`OK` が出ることを確認してください。

```
sudo systemctl start msl-duckdns-update.service
sudo journalctl -u msl-duckdns-update.service -n 5 --no-pager
```

VPN サーバーをセットアップし直した場合は、そのときに入力したトークンで両方とも書き直されます。
