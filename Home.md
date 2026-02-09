# MSL Setup Wiki

This wiki documents **the exact impact, guarantees, and recovery procedures**
of MSL Setup on existing Proxmox environments.

> **Conclusion**
> MSL Setup is designed to be **add-only**.
> It does **not modify or delete existing configurations**.
> Every resource it touches is explicitly documented.

---

## 📌 Key Documents

- 👉 [Impact on Existing Environment (English)](./Impact-on-Existing-Environment)
- 👉 [既存環境への影響について（日本語）](./既存環境への影響について)

---

## 📚 How to Read This Wiki

- **If you are considering installation**
  - → Start with *Impact on Existing Environment*

- **If you are responsible for security or operations review**
  - → Refer to the section listing *VNet / IPSet / Zone names used by MSL*

- **If you need rollback or recovery procedures**
  - → See *Case-by-case Recovery Procedures* in the impact document

---

🔙 Back to README  
https://github.com/zelogx/msl-setup#readme
