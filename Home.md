# MSL Setup Wiki

This wiki documents **the exact impact, guarantees, and recovery procedures**
of MSL Setup on existing Proxmox environments.

> **Conclusion**
> MSL Setup is designed to be **add-only**.
> It does **not modify or delete existing configurations**.
> Every resource it touches is explicitly documented.

---

## 📌 Key Documents

**English**
- [Proxmox Multi-tenant Guide](./Proxmox-Multi%E2%80%90tenant-Guide)
- [Environmental Integrity & System Impact Report (English)](./Environmental-Integrity-&-System-Impact-Report)
- [Data sent During Setup (Zelogs-probe)](./Data-Sent-During-Setup-(zelogx%E2%80%90probe))
- [Optional: Skipping Automated VPN Setup](./Optional:-Skipping-Automated-VPN-Setup)
- [2026 Edition: Proxmox Multi‐Tenant VPC Platform Landscape](./2026-Edition:-Proxmox-Multi%E2%80%90Tenant---VPC-Platform-Landscape-(Opinionated))
- [I Tried Installing a Multi-Tenant Enabler on My Home PVE - Installation](./I-Tried-Installing-a-Multi%E2%80%90Tenant-Enabler-on-My-Home-PVE-%E2%80%93-Installation)
- [I Tried Installing a Multi-Tenant Enabler on My Home PVE - Use-cases](./I-Tried-Installing-a-Multi%E2%80%90Tenant-Tool-on-My-Home-PVE:-Use-Cases)
- [Network Addresses (00_configNetwork.sh)](./Network-Addresses-(00_configNetwork.sh))
- [Security and Design Choices (FAQ)](./Security-and-Design-Choices-(FAQ))
- [Extension Point: User Hook (msl-gw-hook.local.sh)](./Extension-Point:-User-Hook-(msl%E2%80%90gw%E2%80%90hook.local.sh))
- [Choosing a VPN Server: Pritunl vs NetBird](./Choosing-a-VPN-Server:-Pritunl-vs-NetBird)
- [NetBird Prerequisites](https://github.com/zelogx/msl-setup/wiki/NetBird-Prerequisites)
- [NetBird Prerequisites: Using DuckDNS](./NetBird-Prerequisites:-Using-DuckDNS)
- [NetBird Prerequisites: Using Your Own Domain](./NetBird-Prerequisites:-Using-Your-Own-Domain)
- [NetBird Prerequisites: Creating a Cloudflare API Token](./NetBird-Prerequisites:-Creating-a-Cloudflare-API-Token)
- [Upgrading from an Older Version (MSL Migration Helper Beta)](./Upgrading-from-an-Older-Version-(MSL-Migration-Helper-beta))

**Japanese**
- [Proxmox マルチテナントガイド](./Proxmox-マルチテナントガイド)
- [既存環境への影響について（日本語）](./既存環境への影響について)
- [送信される情報について（日本語）](./送信される情報について（zelogx‐probe）)
- [Multi-tenant EnablerをProxmoxに入れてみた話。インストール編（日本語）](./自宅のPVEにマルチテナント化ツールを入れてみました。インストール編)
- [Multi-tenant EnablerをProxmoxに入れてみた話。使い道編](./自宅のPVEにマルチテナント化ツールを入れてみました。使い道編)
- [ネットワークアドレスの設定（00_configNetwork.sh）](./ネットワークアドレスの設定（00_configNetwork.sh）)
- [セキュリティと設計上の選択（FAQ）](./セキュリティと設計上の選択（FAQ）)
- [拡張ポイント: ユーザーフック（msl-gw-hook.local.sh）](./拡張ポイント:-ユーザーフック（msl‐gw‐hook.local.sh）)
- [VPN サーバーの選び方: Pritunl 版と NetBird 版の比較](./VPN-サーバーの選び方:-Pritunl-版と-NetBird-版の比較)
- [NetBird 版の事前準備](./NetBird-%E7%89%88%E3%81%AE%E4%BA%8B%E5%89%8D%E6%BA%96%E5%82%99)
- [NetBird 版の準備: DuckDNS を使う場合](./NetBird-版の準備:-DuckDNS-を使う場合)
- [NetBird 版の準備: 独自ドメインを使う場合](./NetBird-版の準備:-独自ドメインを使う場合)
- [NetBird 版の準備: Cloudflare API トークンの作り方](./NetBird-版の準備:-Cloudflare-API-トークンの作り方)
- [旧版からのアップグレード（MSL migration helper β）](./旧版からのアップグレード（MSL-migration-helper-β）)
---

## 📚 How to Read This Wiki

- **If you are considering installation**
- **If you are responsible for security or operations review**
- **If you need rollback or recovery procedures**
  - → Start with *Impact on Existing Environment*

---

🔙 Back to README  
https://github.com/zelogx/msl-setup#readme
