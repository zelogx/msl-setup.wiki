# NetBird 版の事前準備（ドメインと証明書）

NetBird をセルフホストするには、ドメイン名が必須です。
ご自分の状況に合わせて、以下の 3 つの方法から選んでください。
準備は `02_vpnSetup.sh` を実行する前に済ませておいてください。

| ご自分の状況 | 方法 | 事前に用意するもの | サーバー証明書 |
|---|---|---|---|
| ドメインを持っていない | A. DuckDNS（無償） | DuckDNS のサブドメインと API トークン | MSL Setup が自動で取得・更新 |
| 独自ドメインを Cloudflare で管理している（これから Cloudflare で取得する場合も含む） | B. Cloudflare | DNS を編集できる Cloudflare API トークン | MSL Setup が自動で取得・更新 |
| 独自ドメインを Cloudflare 以外で管理している | C. 手動（manual） | DNS レコード 2 件とサーバー証明書 | ご自身で取得・更新 |

## A. DuckDNS を使う（ドメインを持っていない場合）

無償のダイナミック DNS サービス「DuckDNS」でサブドメインを取得し、
そのサブドメインと API トークンを MSL Setup に指定してください。
管理用ドメイン名の構成と、サーバー証明書の取得・自動更新は MSL Setup が行います。

| 用途 | FQDN |
|---|---|
| NetBird 接続エンドポイント | `<サブドメイン>.duckdns.org` |
| NetBird 管理ダッシュボード | `admin.<サブドメイン>.duckdns.org` |

事前に DuckDNS へのアカウント登録、サブドメインの取得、API トークンの確認が必要です。
手順: [日本語](https://github.com/zelogx/msl-setup/wiki/NetBird-%E7%89%88%E3%81%AE%E6%BA%96%E5%82%99:-DuckDNS-%E3%82%92%E4%BD%BF%E3%81%86%E5%A0%B4%E5%90%88) / [English](https://github.com/zelogx/msl-setup/wiki/NetBird-Prerequisites:-Using-DuckDNS)

## B. Cloudflare を使う（独自ドメインを Cloudflare で管理している場合）

DNS を編集できる Cloudflare の API トークンを用意してください。
セットアップ中に NetBird 用のドメイン名（例: `netbird.example.com`）を入力すると、
MSL Setup が Cloudflare への DNS 登録と、Let's Encrypt によるサーバー証明書の取得・自動更新を行います。

| 用途 | FQDN |
|---|---|
| NetBird 接続エンドポイント | `<入力したドメイン名>`（例: `netbird.example.com`） |
| NetBird 管理ダッシュボード | `admin.<入力したドメイン名>`（例: `admin.netbird.example.com`） |

ご注意:

- ドメインそのもの（例: `example.com`）ではなく、NetBird 専用の名前（例: `netbird.example.com`）を使ってください。
- MSL Setup はレコードを「DNS only」で作ります。プロキシ（オレンジの雲）は使えません。
- 2 つの名前のどちらかに CNAME がある場合や、同じ種類のレコード（A または AAAA）が 2 つ以上ある場合、MSL Setup は何も変更せずに止まります。不要なレコードを削除してから実行し直してください。
- 登録した後も、MSL Setup がレコードを 5 分ごとに確かめて直します。ご自分では変更しないでください。

API トークンの作り方: [日本語](https://github.com/zelogx/msl-setup/wiki/NetBird-%E7%89%88%E3%81%AE%E6%BA%96%E5%82%99:-Cloudflare-API-%E3%83%88%E3%83%BC%E3%82%AF%E3%83%B3%E3%81%AE%E4%BD%9C%E3%82%8A%E6%96%B9) / [English](https://github.com/zelogx/msl-setup/wiki/NetBird-Prerequisites:-Creating-a-Cloudflare-API-Token)

## C. 手動で設定する（独自ドメインを Cloudflare 以外で管理している場合）

以下の 2 つの FQDN をお使いの DNS サービスにご自身で登録し、
両方に対応するサーバー証明書もご自身で取得してください。
証明書の更新（有効期限が切れる前の差し替え）もご自身で行っていただく必要があります。

| 用途 | FQDN |
|---|---|
| NetBird 接続エンドポイント | `<ご自身のドメイン名>`（例: `netbird.example.com`） |
| NetBird 管理ダッシュボード | `admin.<ご自身のドメイン名>`（例: `admin.netbird.example.com`） |

DNS レコードの登録は、回線によって時期が違います（DNS のサービスにプロキシの機能がある場合は「DNS only」にしてください）。

| 回線 | 登録するレコード | 登録する時期 |
|---|---|---|
| IPv4 の着信を受けられる（ルーターでポートフォワードができる） | 2 つの名前の A = ルーターの公開 IPv4（AAAA は置かない） | `02_vpnSetup.sh` の実行前 |
| DS-Lite など（IPv4 のポートフォワードができない） | 2 つの名前の AAAA = NetBird の CT の IPv6（A は置かない） | `02_vpnSetup.sh` の途中。CT を作った後にアドレスが表示され、登録されるまで最大 10 分待ちます |

- 公開 IPv4 が変わったときは、ご自身でレコードを直してください。
- DS-Lite の場合、`02_vpnSetup.sh` を再実行すると CT の IPv6 が変わります。そのときは表示されたアドレスで登録し直してください。

サーバー証明書と秘密鍵は、PVE ホスト上のファイルとして用意し、`02_vpnSetup.sh` の質問でそのパスを指定します。

- 1 枚の証明書で、2 つの名前の両方に有効であること（SAN に両方の名前、またはドメインとワイルドカード `*.<ご自身のドメイン名>`）
- 証明書は PEM 形式で、中間証明書を含むこと
- 秘密鍵は PEM 形式で、暗号化されていないこと
- 有効期限が切れていないこと

さらに詳しい手順（auto 方式との違いなど）は wiki の manual 方式をご確認ください: [日本語](https://github.com/zelogx/msl-setup/wiki/NetBird-%E7%89%88%E3%81%AE%E6%BA%96%E5%82%99:-%E7%8B%AC%E8%87%AA%E3%83%89%E3%83%A1%E3%82%A4%E3%83%B3%E3%82%92%E4%BD%BF%E3%81%86%E5%A0%B4%E5%90%88) / [English](https://github.com/zelogx/msl-setup/wiki/NetBird-Prerequisites:-Using-Your-Own-Domain)
