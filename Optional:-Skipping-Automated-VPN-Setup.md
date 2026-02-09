## Optional: Skipping Automated VPN Setup

If you prefer to manage your own VPN (e.g., using Tailscale, Site-to-Site VPN, or manual WireGuard config) or cannot modify your router's port forwarding rules, you can stop after Phase 1.

- **Phase 1 Only:** Run `./01_networkSetup.sh`. This builds the core multi-tenancy foundation (SDN Zones, VNets, IPSet, and Firewall rules) on Proxmox.
- **Custom VPN:** Instead of running `./02_vpnSetup.sh`, you can manually deploy your own gateway VM and connect it to the `vpndmzvn` VNet.

**Note:** If you choose this path, you are responsible for ensuring reachability and routing to the tenant networks (`vnetpjXX`).