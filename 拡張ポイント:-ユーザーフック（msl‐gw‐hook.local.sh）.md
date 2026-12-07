MSL Setup は、ゲートウェイの IP（`vpndmzvn` / `vnetpjNN`）と VPN プールへの戻り経路を自動で付け外しします。

- クラスタ: MASTER / BACKUP / FAULT / STOP になったノードで、keepalived が `/usr/local/bin/msl-vip-hook.sh` を呼びます。
- 非クラスタ: MSL のインターフェースの up / down で、`/etc/network/if-up.d/mslsetup-vxlan-gw` と `/etc/network/if-down.d/mslsetup-vxlan-gw` が動きます。

これらのスクリプトは MSL Setup が作り直すので、編集しないでください。独自の処理（例: テナント内の VM の先にあるネットワークへの経路）を追加したい場合は、ユーザーフックを編集します。

```
/etc/pve/mslsetup/msl-gw-hook.local.sh           # 利用者のフック（MSL Setup は上書きしません）
/etc/pve/mslsetup/msl-gw-hook.local.sh.example   # 最新のひな形（インストールのたびに上書きされます）
```

- インストール時、`msl-gw-hook.local.sh` が無い場合だけ、ひな形から作成します。`/etc/pve` はクラスタ内で共有されるので、全ノードで同じファイルが使われます。
- ゲートウェイの付け外しの最後、MSL Setup 自身の処理（IP・経路の設定や削除、GARP）が終わった後に呼ばれます。

  ```
  msl-gw-hook.local.sh <ACTION> [IFACE]
    ACTION = master | backup | fault | stop    （非クラスタ: if-up → master、if-down → stop）
    IFACE  = インターフェース名（非クラスタのみ。クラスタでは空）
  ```

- `bash` で実行します（`/etc/pve` 上のファイルには実行権限を付けられないため）。30 秒で打ち切られます。失敗やタイムアウトは syslog（タグ `msl-keepalived` または `mslsetup-vxlan-gw`）に記録され、MSL Setup 自身の処理は止まりません。
- 非クラスタでは、MSL のインターフェース（`vpndmzvn`, `vnetpjNN`）ごとに 1 回ずつ呼ばれます。特定のインターフェースに依存する処理は `IFACE` を確認してください。
- 各コマンドは何度実行しても同じ結果になるように書いてください（追加は `ip route replace ...`、削除は `ip route del ... 2>/dev/null || true`）。例はひな形にあります。

例（テナント 03 の VM `172.16.18.10` の先にある `172.18.16.0/24` への経路）:

```bash
case "$ACTION" in
    master)
        if [[ -z "$IFACE" || "$IFACE" == "vnetpj03" ]]; then
            ip route replace 172.18.16.0/24 via 172.16.18.10 dev vnetpj03
        fi
        ;;
    backup|fault|stop)
        if [[ -z "$IFACE" || "$IFACE" == "vnetpj03" ]]; then
            ip route del 172.18.16.0/24 via 172.16.18.10 dev vnetpj03 2>/dev/null || true
        fi
        ;;
esac
```

**アンインストール:** アンインストールは既存環境に影響を残しません。ただし、利用者が作成した拡張ファイル `/etc/pve/mslsetup/msl-gw-hook.local.sh` は残します。呼び出し元が削除されるため、残っても動作しません。完全に削除したい場合は、手動で削除してください（`.example` はアンインストールで削除されます）。
