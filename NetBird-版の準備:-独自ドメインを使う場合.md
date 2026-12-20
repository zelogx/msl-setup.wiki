MSL Setup の NetBird 版で、独自ドメインを使う場合の準備です。DuckDNS（無料）を使う場合は [[NetBird 版の準備: DuckDNS を使う場合]] を参照してください。

## 用意するもの

- NetBird 専用のホスト名（例 `netbird.example.com`）。ドメインそのもの（`example.com`）は使わないでください。管理者の端末では、この名前の下のすべての名前を NetBird の DNS で解決するため、ドメイン全体を使うとほかの名前が引けなくなります。管理者用に `admin.netbird.example.com` も使います
- 次のどちらか
  - **auto**: ドメインの DNS を Cloudflare で管理している場合。API トークンを用意します。DNS レコードと証明書は MSL Setup が用意します
  - **manual**: それ以外の場合。DNS レコードの登録と、証明書の用意をご自身で行います
    - 証明書と鍵のファイル（PEM 形式、中間証明書を含む）。`<ホスト名>` と `admin.<ホスト名>` の両方に有効なもの
    - 証明書の更新もご自身で行います

## DNS レコードを誰が書くか

| 方式 | 回線 | レコード | 誰が書くか |
|---|---|---|---|
| auto | IPv4 のポートフォワードができる | 2 つの名前の A（ルーターの公開 IPv4） | MSL Setup（作成し、公開 IPv4 が変わったときも 5 分ごとに直す） |
| auto | DS-Lite など | 2 つの名前の AAAA（NetBird CT の IPv6） | MSL Setup（作成し、CT の IPv6 が変わったときも 5 分ごとに直す） |
| manual | IPv4 のポートフォワードができる | 2 つの名前の A（ルーターの公開 IPv4） | ご自身（MSL Setup の実行前に登録。公開 IPv4 が変わったときもご自身で直す） |
| manual | DS-Lite など | 2 つの名前の AAAA（NetBird CT の IPv6） | ご自身（MSL Setup の実行中に表示される IPv6 で登録。登録されるまで MSL Setup は最大 10 分待ちます。VPN サーバーをセットアップし直したときは登録し直す） |

置いてはいけないレコードもあります。IPv4 のポートフォワードを使う場合は AAAA を、DS-Lite の場合は A を置かないでください。古いレコードが残っていると接続できない端末が出るため、MSL Setup は警告を出します。

auto では、トークンを用意すれば DNS レコードの作業はありません。

## auto: Cloudflare の API トークン

- 権限: **DNS Write**（テンプレート「Edit zone DNS」）だけで足ります。
- 対象: Specified Domains で、使うドメインだけに絞ってください。
- トークンは MSL Setup の実行時に入力します。トークンは NetBird CT の中に保存され（root だけが読めます）、DNS レコードと証明書の更新に使い続けます。PVE ホストには残りません。作成時の画面でしか表示されないので、控えておいてください。
- 作り方は [[NetBird 版の準備: Cloudflare API トークンの作り方]] を参照してください（Cloudflare の公式ドキュメント: [Create API token](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/)）

MSL Setup はこのトークンで、上の表の DNS レコードと、Let's Encrypt の証明書の取得・更新（`_acme-challenge` の TXT レコードを一時的に作って消す）を行います。それ以外の Cloudflare の設定は変えません。

## 注意

- 同じ名前に、MSL Setup が書く種類のレコード（A か AAAA）が 2 個以上あると、どれを使うか判断できないため、エラーで止まります。1 個だけにしてから実行してください。
- auto では、同じ名前に CNAME レコードがあると、案内を表示して止まります。CNAME を消してから実行してください。
- MSL Setup が作ったレコードのプロキシ（オレンジの雲）をオンにしないでください。接続できなくなります。
- アンインストールしても、DNS レコードは消しません。使わなくなったときは、ご自身で消してください。

## manual: 証明書の設定

1. 証明書（中間証明書を含む PEM）と秘密鍵（暗号化していない PEM）のファイルを、PVE ホストの上に置きます。1 枚の証明書で `<ホスト名>` と `admin.<ホスト名>` の両方に有効なもの（SAN に両方の名前、または `<ホスト名>` と `*.<ホスト名>`）を用意してください。
2. `02_vpnSetup.sh` の「証明書 [auto/manual]」で `manual` を選び、続けて証明書と秘密鍵のファイルのパスを入力します。
3. MSL Setup は、鍵が証明書と対応していること、両方の名前に有効であること、期限が切れていないことを確かめてから、NetBird CT にコピーします。条件に合わない場合は、何も変えずに止まります。
- パスは保存しません。`02_vpnSetup.sh` を実行し直すときは、もう一度入力します（そのときの証明書のファイルを指定してください）。

## manual: 証明書の更新

- 期限が切れる前に、新しい証明書と鍵に差し替えてください。期限と差し替えの手順（コマンド）は、Proxmox の GUI の NetBird CT の notes にあります。
- 残りが 20 日を切ると、1 日 1 回の確認（`mslnb check`、`mslnb status`）が警告を出します。