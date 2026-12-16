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
- [Data sent During Setup (Zelogs-probe)](https://github.com/zelogx/msl-setup/wiki/Data-Sent-During-Setup-(zelogx%E2%80%90probe))
- [Optional: Skipping Automated VPN Setup](./Optional:-Skipping-Automated-VPN-Setup)
- [2026 Edition: Proxmox Multi‐Tenant VPC Platform Landscape](https://github.com/zelogx/msl-setup/wiki/2026-Edition:-Proxmox-Multi%E2%80%90Tenant---VPC-Platform-Landscape-(Opinionated))
- [I Tried Installing a Multi-Tenant Enabler on My Home PVE - Installation](https://github.com/zelogx/msl-setup/wiki/I-Tried-Installing-a-Multi%E2%80%90Tenant-Enabler-on-My-Home-PVE-%E2%80%93-Installation)
- [I Tried Installing a Multi-Tenant Enabler on My Home PVE - Use-cases](./I-Tried-Installing-a-Multi%E2%80%90Tenant-Tool-on-My-Home-PVE:-Use-Cases)
- [Network Addresses (00_configNetwork.sh)](./Network-Addresses-(00_configNetwork.sh))
- [Security and Design Choices (FAQ)](./Security-and-Design-Choices-(FAQ))
- [Extension Point: User Hook (msl-gw-hook.local.sh)](./Extension-Point:-User-Hook-(msl%E2%80%90gw%E2%80%90hook.local.sh))
- [Choosing a VPN Server: Pritunl vs NetBird](./Choosing-a-VPN-Server:-Pritunl-vs-NetBird)
- [NetBird Prerequisites: Using DuckDNS](./NetBird-Prerequisites:-Using-DuckDNS)
- [NetBird Prerequisites: Using Your Own Domain](./NetBird-Prerequisites:-Using-Your-Own-Domain)
- [NetBird Prerequisites: Creating a Cloudflare API Token](./NetBird-Prerequisites:-Creating-a-Cloudflare-API-Token)
- [Upgrading from an Older Version (MSL Migration Helper)](https://github.com/zelogx/msl-setup/wiki/Upgrading-from-an-Older-Version-(MSL-Migration-Helper,-beta))

**Japanese**
- [Proxmox マルチテナントガイド](https://github.com/zelogx/msl-setup/wiki/Proxmox-%E3%83%9E%E3%83%AB%E3%83%81%E3%83%86%E3%83%8A%E3%83%B3%E3%83%88%E3%82%AC%E3%82%A4%E3%83%89)
- [既存環境への影響について（日本語）](./既存環境への影響について)
- [送信される情報について（日本語）](https://github.com/zelogx/msl-setup/wiki/%E9%80%81%E4%BF%A1%E3%81%95%E3%82%8C%E3%82%8B%E6%83%85%E5%A0%B1%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6%EF%BC%88zelogx%E2%80%90probe%EF%BC%89)
- [Multi-tenant EnablerをProxmoxに入れてみた話。インストール編（日本語）](./%E8%87%AA%E5%AE%85%E3%81%AEPVE%E3%81%AB%E3%83%9E%E3%83%AB%E3%83%81%E3%83%86%E3%83%8A%E3%83%B3%E3%83%88%E5%8C%96%E3%83%84%E3%83%BC%E3%83%AB%E3%82%92%E5%85%A5%E3%82%8C%E3%81%A6%E3%81%BF%E3%81%BE%E3%81%97%E3%81%9F%E3%80%82%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E7%B7%A8)
- [Multi-tenant EnablerをProxmoxに入れてみた話。使い道編](./%E8%87%AA%E5%AE%85%E3%81%AEPVE%E3%81%AB%E3%83%9E%E3%83%AB%E3%83%81%E3%83%86%E3%83%8A%E3%83%B3%E3%83%88%E5%8C%96%E3%83%84%E3%83%BC%E3%83%AB%E3%82%92%E5%85%A5%E3%82%8C%E3%81%A6%E3%81%BF%E3%81%BE%E3%81%97%E3%81%9F%E3%80%82%E4%BD%BF%E3%81%84%E9%81%93%E7%B7%A8)
- [ネットワークアドレスの設定（00_configNetwork.sh）](./%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E3%82%A2%E3%83%89%E3%83%AC%E3%82%B9%E3%81%AE%E8%A8%AD%E5%AE%9A%EF%BC%8800_configNetwork.sh%EF%BC%89)
- [セキュリティと設計上の選択（FAQ）](./%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3%E3%81%A8%E8%A8%AD%E8%A8%88%E4%B8%8A%E3%81%AE%E9%81%B8%E6%8A%9E%EF%BC%88FAQ%EF%BC%89)
- [拡張ポイント: ユーザーフック（msl-gw-hook.local.sh）](./%E6%8B%A1%E5%BC%B5%E3%83%9D%E3%82%A4%E3%83%B3%E3%83%88:-%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E3%83%95%E3%83%83%E3%82%AF%EF%BC%88msl%E2%80%90gw%E2%80%90hook.local.sh%EF%BC%89)
- [VPN サーバーの選び方: Pritunl 版と NetBird 版の比較](./VPN-%E3%82%B5%E3%83%BC%E3%83%90%E3%83%BC%E3%81%AE%E9%81%B8%E3%81%B3%E6%96%B9:-Pritunl-%E7%89%88%E3%81%A8-NetBird-%E7%89%88%E3%81%AE%E6%AF%94%E8%BC%83)
- [NetBird 版の準備: DuckDNS を使う場合](./NetBird-%E7%89%88%E3%81%AE%E6%BA%96%E5%82%99:-DuckDNS-%E3%82%92%E4%BD%BF%E3%81%86%E5%A0%B4%E5%90%88)
- [NetBird 版の準備: 独自ドメインを使う場合](./NetBird-%E7%89%88%E3%81%AE%E6%BA%96%E5%82%99:-%E7%8B%AC%E8%87%AA%E3%83%89%E3%83%A1%E3%82%A4%E3%83%B3%E3%82%92%E4%BD%BF%E3%81%86%E5%A0%B4%E5%90%88)
- [NetBird 版の準備: Cloudflare API トークンの作り方](./NetBird-%E7%89%88%E3%81%AE%E6%BA%96%E5%82%99:-Cloudflare-API-%E3%83%88%E3%83%BC%E3%82%AF%E3%83%B3%E3%81%AE%E4%BD%9C%E3%82%8A%E6%96%B9)
- [旧版からのアップグレード（MSL migration helper β）](https://github.com/zelogx/msl-setup/wiki/%E6%97%A7%E7%89%88%E3%81%8B%E3%82%89%E3%81%AE%E3%82%A2%E3%83%83%E3%83%97%E3%82%B0%E3%83%AC%E3%83%BC%E3%83%89%EF%BC%88MSL-migration-helper-%CE%B2%EF%BC%89)
---

## 📚 How to Read This Wiki

- **If you are considering installation**
- **If you are responsible for security or operations review**
- **If you need rollback or recovery procedures**
  - → Start with *Impact on Existing Environment*

---

🔙 Back to README  
https://github.com/zelogx/msl-setup#readme
