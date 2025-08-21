# Week 1 – LAN Basics

**Objective:** Build a 2‑PC LAN on a 2960 switch, assign IPs, verify connectivity with ping, observe ARP/ICMP, and apply basic switch hardening.

## IP Plan
- Network: 192.168.10.0/24
- PC1: 192.168.10.10/24
- PC2: 192.168.10.11/24

## Steps
1. Place 2× PCs + 1× 2960 switch; connect with straight‑through cables.
2. Set IPs on both PCs (no gateway).
3. `ping` PC2 from PC1 (first ping may time out due to ARP).
4. Simulation Mode: filter **ARP** and **ICMP** and watch the frames.
5. Basic switch hardening (see config).

## Results / Screenshots
- `ping` success ✔
- `show mac address-table` shows PC MACs on Fa0/1 and Fa0/2 ✔
- Add `topology.png` here.

## Troubleshooting Notes
- Cable/port status green?
- Same subnet & mask?
- Second ping succeeds after ARP?

## Real‑World Tie‑In
Same‑VLAN host connectivity and baseline switch security you’ll use on Guard stacks and in corporate networks.
