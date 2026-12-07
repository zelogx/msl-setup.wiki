**Q: How does MSL Setup provide VXLAN gateway failover without enterprise-grade network equipment?**

**A:** MSL Setup v2.0 keeps the isolated project networks available across cluster nodes with automatic VXLAN gateway failover inside the Proxmox cluster.

In other words, it is a lightweight design like a floating VTEP / floating VXLAN gateway, built entirely within the Proxmox cluster.

- **No external network appliances**: the failover runs on the Proxmox nodes and does not depend on dedicated external routers or enterprise switching.
- **Fits real-world environments**: it works with ordinary switches, including those of small offices and home labs.
- **Why not EVPN?** EVPN is powerful, but it generally assumes a larger network design and more advanced external networking. MSL Setup favors a lighter, practical design that suits Proxmox-based lab environments without making the infrastructure needlessly complex.
- **Operational benefit**: if a cluster node fails, the automatic VXLAN gateway failover keeps the isolated project networks reachable.

This gives you isolated development networks across the whole cluster with a simpler setup and less operational work.
In short, the gateway failover problem is solved inside the Proxmox cluster instead of being pushed to external network equipment.

---

**Q: Can VM hopping be prevented?**

**A:** Yes. Isolation is enforced at the lab (tenant) boundary.

- **Within a lab**: VMs in the same lab can talk to each other, giving the freedom needed to test realistic apps, clusters and services.
- **Between labs**: nftables and Proxmox SDN (the "Multiverse Enforcer") block traffic between project zones.
- **From a lab to the host / management**: forwarding to anything other than the VPN client pool and the upstream gateway is blocked by default. The host management network and other labs stay invisible.

---

**Q: How are API tokens and permissions handled?**

**A:** Zelogx MSL Setup does not use Proxmox API tokens. It runs locally on the node and uses the native Proxmox CLI (`pvesh` and related tools) as root.

- **Why root?** Configuring SDN objects, bridges and nftables are system-level operations on Proxmox and require privileges.
- **Design choice**: it relies on the existing Proxmox permission model instead of adding another API surface and token lifecycle. The changes are visible as standard Proxmox SDN / firewall settings, so there is nothing extra to audit or harden.
