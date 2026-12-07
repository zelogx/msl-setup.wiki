MSL Setup の NetBird 版で、独自ドメインを使う場合の準備です。DuckDNS（無料）を使う場合は [[NetBird 版の準備: DuckDNS を使う場合]] を参照してください。

## 用意するもの

- 独自ドメインのホスト名（例 `netbird.example.com`）。管理者用に `admin.netbird.example.com` も使います
- 次のどちらか
  - **auto**: ドメインの DNS を Cloudflare で管理している場合。API トークンを用意します
  - **manual**: それ以外の DNS の場合。DNS レコードはご自身で登録します

## DNS レコードを誰が書くか

| 方式 | 回線 | レコード | 誰が書くか |
|---|---|---|---|
| auto | IPv4 のポートフォワードができる | 2 つの名前の A（ルーターの公開 IPv4） | MSL Setup（作成し、公開 IPv4 が変わったときも 5 分ごとに直す） |
| auto | DS-Lite など | 2 つの名前の AAAA（NetBird CT の IPv6） | MSL Setup（作成し、CT の IPv6 が変わったときも 5 分ごとに直す） |
| manual | IPv4 のポートフォワードができる | 2 つの名前の A（ルーターの公開 IPv4） | ご自身（MSL Setup の実行前に登録。公開 IPv4 が変わったときもご自身で直す） |
| manual | DS-Lite など | 2 つの名前の AAAA（NetBird CT の IPv6） | ご自身（MSL Setup の実行中に表示される IPv6 で登録。VPN サーバーをセットアップし直したときは登録し直す） |

auto では、トークンを用意すれば DNS レコードの作業はありません。

## auto: Cloudflare の API トークン

- 権限: **DNS Write**（テンプレート「Edit zone DNS」）だけで足ります。
- 対象のゾーン: Specific zone で、使うドメインだけに絞ってください。
- トークンは作成時の画面でしか表示されないので、控えておいてください。MSL Setup の実行時に入力します（入力した値は保存されません）。
- 作り方は [[NetBird 版の準備: Cloudflare API トークンの作り方]] を参照してください（Cloudflare の公式ドキュメント: [Create API token](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/)）

MSL Setup はこのトークンで、上の表の DNS レコードと、Let's Encrypt の証明書の取得・更新（`_acme-challenge` の TXT レコードを一時的に作って消す）を行います。それ以外の Cloudflare の設定は変えません。

## 注意

- 同じ名前に、MSL Setup が書く種類のレコード（A か AAAA）が 2 個以上あると、どれを使うか判断できないため、エラーで止まります。1 個だけにしてから実行してください。
- 同じ名前に CNAME レコードがあると、案内を表示して止まります。CNAME を消してから実行してください。
- MSL Setup が作ったレコードのプロキシ（オレンジの雲）をオンにしないでください。接続できなくなります。
- アンインストールしても、DNS レコードは消しません。使わなくなったときは、ご自身で消してください。
