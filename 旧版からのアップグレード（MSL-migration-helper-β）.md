MSL Setup の旧版は、アンインストールしてから新しい版をインストールすることでアップグレードします。`mslmigrate` は、その間テナントの VM・CT のネットワーク設定を保ち、終わった後に、ご自身で足したファイアウォールやネットワークの設定のうち何が無くなったかを表示して、戻せるようにするコマンドです。

> **β 版です。** 先に[確認済みの範囲](#確認済みの範囲)を読み、失うと困る VM・CT はバックアップを取ってください。

## この手順が必要な版

| 導入している版 | 行うこと |
|---|---|
| v2.2.0 以降 | 不要です。インストールしたディレクトリに上書きで展開するか、`git pull` してください（README の「アップグレード」とリリースノートを参照） |
| v2.0.0 〜 v2.1.4 | このページの手順で行います |
| v1.x | `mslmigrate` は対応していません。v1.x をアンインストールしてから新しい版をインストールしてください |

## 引き継げるもの

| | |
|---|---|
| **`mslmigrate` が戻すもの** | `vnetpjNN` につながる VM・CT の NIC（元の行をそのまま）、所属プール、起動していたかどうか |
| **ご自身で選んで戻すもの** | ファイアウォールのルール・IPSet・エイリアス・セキュリティグループ（`fw-restore`） |
| **差分の表示だけ** | ファイアウォールのオプション、`/etc/network/interfaces`、経路、keepalived（`net-diff`） |
| **引き継げないもの** | VPN サーバーと、その利用者・デバイスの登録。`99_uninstall.sh` が削除します。アップグレードの後に VPN のプロファイルを配り直してください |

対象外: VM・CT のテンプレート、VNet に設定したファイアウォールルール、`vpndmzvn` にご自身でつないだ VM・CT（最後のものは、注意として表示します）。

## 始める前に

- **停止時間**: テナントの VM・CT は、手順 2 から手順 5 まで停止します。
- すべて、MSL Setup を導入したノードで root で実行します。クラスタの全ノードが起動していて、このノードから root で ssh できる必要があります。
- Proxmox の HA で管理している VM・CT は、先に `ignored` にしてください。
- **`msldhcp` で作った DHCP 用の CT** は、ここで削除し、アップグレードの後に作り直してください。ホスト側のファイルが `99_uninstall.sh` で削除されるためです。
- **新しい版は、手順 3 が終わるまで展開しないでください。`git pull` もしないでください。** 新しい版の zip のディレクトリは `msl-setup` で、旧版と同じ名前だと上書きされます。手順 3 で、旧版の `99_uninstall.sh` を使います。
- **QDevice のあるクラスタ**: v2.1.4 以前の版は、アンインストールが途中で失敗します。始める前に、[GitHub の Issue](https://github.com/zelogx/msl-setup/issues) でご連絡ください。

## 手順

### 1. コマンドを取得し、旧版の設定を控える

```bash
mkdir -p -m 700 /root/mslmigrate
curl -fsSL -o /root/mslmigrate/mslmigrate https://raw.githubusercontent.com/zelogx/msl-setup/main/mslmigrate
chmod 755 /root/mslmigrate/mslmigrate

# 旧版のディレクトリで
cp .env /root/mslmigrate/old.env
grep -E '^(NUM_PJ|PJALL_CIDR|VPNDMZ_CIDR|VPN_POOL)=' .env
```

### 2. 設定を保存し、VM・CT を退避する

```bash
/root/mslmigrate/mslmigrate export --dry-run   # スナップショットの保存と対象の一覧だけ。何も変更しません
/root/mslmigrate/mslmigrate export
```

`y` と答えると、次のことを行います。

1. 全ノードに一時ブリッジ `vmbrpjNN` を作ります。物理ポートも IP アドレスも無いので、誤って VM・CT を起動しても外とは通信できません。
2. 一覧の VM・CT をシャットダウンします。強制停止はしません。
3. NIC のブリッジを `vmbrpjNN` に変え、プールから外します。

止まらない VM・CT があれば、ご自身で止めてから `mslmigrate export --resume` を実行してください。

**取りやめるとき**は、手順 3 より前なら、`mslmigrate restore-nics` で元の状態に戻ります。

### 3. 旧版をアンインストールする

**旧版**のディレクトリで実行します。

```bash
./99_uninstall.sh jp
```

### 4. 新しい版をインストールする

旧版のディレクトリが `msl-setup` という名前なら、名前を変えてから、新しい版を置きます。

```bash
mv msl-setup msl-setup.old    # その名前の場合だけ
# Personal 版
git clone https://github.com/zelogx/msl-setup.git
# Pro Corporate 版
unzip msl-setup-pro-x.x.x_corporate.zip
cd msl-setup
```

通常どおりインストールします。`00_configNetwork.sh` では CUSTOM を選び、**`NUM_PJ` と `PJALL_CIDR` を手順 1 で控えた値と同じ**にしてください。VM・CT の中の IP アドレスは変わらないので、違う値にすると通信できなくなります。

```bash
./00_configNetwork.sh jp
./01_networkSetup.sh jp
# 最後に表示されるルーターの設定を確認
./02_vpnSetup.sh jp
# Pro Corporate 版のみ。プールが必要なので、手順 5 より前に実行します
./0301_setupSelfCarePortal.sh jp
```

### 5. VM・CT を戻す

```bash
/root/mslmigrate/mslmigrate restore-nics
```

NIC を元の行に戻し、プールに戻し、動いていたものを起動して、一時ブリッジを削除します。できなかったことがあれば表示されるので、直してから同じコマンドをもう一度実行してください。

### 6. ご自身のフックを移す

`msl-vip-hook.sh` や `mslsetup-vxlan-gw` を直接書き換えていた場合、その行は無くなっています。`mslmigrate net-diff` の出力に残っている行（`-` で始まる行）を、`/etc/pve/mslsetup/msl-gw-hook.local.sh` に移してください。このファイルは、再実行やアンインストールでも残ります。書き方は Wiki の Extension Point: User Hook のページを参照してください。

### 7. ファイアウォールルールを確認する

```bash
/root/mslmigrate/mslmigrate fw-show
```

| 印 | 意味 |
|---|---|
| `=N` | 同じルールが今 N 番にある |
| `~N` | 同じルールが N 番にあるが、有効・無効が違う |
| `+` | 今は無い |
| `new:` | 以前は無かったルール。新しい版が足したものなど |
| `MSL` | コメントが `MSL` で始まる、MSL Setup のルール。新しい版が作り直しているので、**戻さないでください** |

残っているルールも、位置が変わっていることがあります。MSL Setup の新しいルールが上に追加されるためです。ルールは上から順に調べ、最初に一致したものが使われるので、順番には意味があります。

ご自身のルールを戻すには、次のコマンドを使います。

```bash
/root/mslmigrate/mslmigrate fw-restore                  # すべて
/root/mslmigrate/mslmigrate fw-restore --scope cluster  # 1 か所だけ: cluster、node:名前、guest:VMID、group:名前
```

| 入力 | 動作 |
|---|---|
| `20` | 旧 20 番のルールを末尾に追加 |
| `20 to 5` | 旧 20 番のルールを 5 番に追加 |
| `m 12 5` | 今 12 番にあるルールを 5 番に移動 |
| 空 または `q` | この場所を終わる |

ACCEPT のルールを、MSL Setup の DROP のルールより上に置くと、テナントの間の通信を許してしまうことがあります。意図した場合だけにしてください。

### 8. そのほかの差分を確認する

```bash
/root/mslmigrate/mslmigrate net-diff
```

MSL Setup が作るアドレスや経路の違いは正常です。ご自身で足した行が無くなっていないかを見てください。

### 9. 片付け

問題が無ければ、スナップショットを削除してください。keepalived のパスワードなどの秘密情報が入っています。

```bash
rm -r /root/mslmigrate
```

## 既知の問題

- **大きな IPSet は時間がかかります。** 1 エントリずつ追加するので、国別アドレスのような 3500 エントリの IPSet では 20〜30 分ほどかかります。100 エントリごとに進み具合を表示します。IPSet を作るスクリプトをお持ちなら、そちらを実行するほうが早いことがあります。
- メッセージは英語だけです。

## 確認済みの範囲

| | |
|---|---|
| **確認済み** | QDevice 付きの 2 ノードのクラスタ、停止中の VM 4 台、Pro Corporate 版（プールあり）、v2.0.1（Pritunl 版）から v2.2.3（NetBird 版）。<br>3 ノードのクラスタ（同じ版の入れ直し）: CT、起動中の VM・CT のシャットダウンと起動、別ノードのゲスト、止まらない VM の `--resume` と取りやめ、FW ルール・エイリアス・IPSet・セキュリティグループを元の位置に戻すこと。<br>単一ノード、v2.1.4 から新しい版（ネットワークだけ。VPN サーバーなし）: 起動中の VM・CT で同じ確認 |
| **実機では未確認** | HA の VM・CT |

コマンドは、1 件目（2 ノードのクラスタ）の確認の後に修正しています。プールの復帰は、修正後の版では模擬の Proxmox VE でだけテストしています。

問題があれば [GitHub Issues](https://github.com/zelogx/msl-setup/issues) でお知らせください。スナップショットには秘密情報が入っているので、添付しないでください。
