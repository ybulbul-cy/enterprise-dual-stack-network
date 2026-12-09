# Enterprise Dual-Stack Network & High-Availability Core

A fully redundant IPv4/IPv6 enterprise network on a three-tier model (core, distribution, access) — designed, addressed, hardened and tested end to end in **Cisco Packet Tracer**.

**Case file:** https://ybulbul-cy.github.io/portofolio/work/dual-stack-network/

![Schematic of the topology](docs/schematic.png)

| | |
|---|---|
| Tool | Cisco Packet Tracer — open [`enterprise-dual-stack-network.pkt`](enterprise-dual-stack-network.pkt) |
| Core | 4 routers (R1–R4) in a full mesh: 6 links |
| Distribution | 2 redundant pairs of multilayer switches: SW11/SW12 and SW21/SW22 |
| Access | 12 user VLANs: 11–16 and 21–26 |
| Status | Complete — full dual-stack connectivity validated |

## Design

- **Hierarchical model** — core, distribution and access layers.
- **Redundancy** — a full-mesh core between R1–R4 and dual distribution switches per site, so no single link or device failure cuts a site off.
- **Dual stack** — IPv4 and IPv6 run natively on every node at the same time.

## Addressing

### IPv4

| Segment | Pattern | How to read it |
|---|---|---|
| Router ↔ router | `10.0.xx.y` | `xx` = the two connected routers; `y` = 1 for the lower device ID, 2 for the higher |
| Router ↔ switch | `10.0.yyx.z` | `yy` = switch ID, `x` = router ID; `z` = 1 for the router, 2 for the switch |
| User VLANs | `192.168.xx.y` | `xx` = VLAN; hosts get `y` from DHCP |

Example: `10.0.12.0/30` is the R1–R2 link; `10.0.214.0/30` joins switch 21 to router 4.

### IPv6

| Segment | Pattern | Why |
|---|---|---|
| Core links | `2001:xx::y/126` | Structured to conserve address space |
| User VLANs | `2002:xx::/64` | Standard LAN prefix length |

### Subnetting & VLSM

| Network | Prefix | Reason |
|---|---|---|
| IPv4 core links | /30 (255.255.255.252) | Exactly two usable addresses for point-to-point links |
| IPv4 user networks | /24 (255.255.255.0) | 254 usable addresses per VLAN |
| IPv6 core links | /126 | Cisco best practice for point-to-point IPv6; protects against neighbor-cache exhaustion |
| IPv6 user networks | /64 | The universal IPv6 LAN size, needed for SLAAC and NDP |

## Layer 2 — switching

- **VLANs & trunking** — access VLANs 11–16 and 21–26, carried across the backbone on 802.1Q trunks.
- **Spanning Tree** — distribution switches set as root primary/secondary to balance load and prevent loops.
- **PortFast** — on access edge ports (`switchport mode access`) so PCs skip the STP delay and DHCP doesn't time out.

## Layer 3 — routing & high availability

- **OSPFv2** — process 1, area 0, on all routers and layer-3 switches.
- **OSPFv3** — process 1, area 0, enabled per interface; the IPv4 addresses double as the 32-bit router IDs.
- **HSRP (IPv4)** — priority 110 active / 90 standby, with preempt, on the distribution switches.
- **HSRPv2 (IPv6)** — `standby ipv6 autoconfig` generates link-local (FE80::) gateways automatically.

## Cabling & serial links

- Crossover cables between like devices (router–router, switch–switch); straight-through between unlike devices.
- R1 is DCE to R2 and R3 (clock rate 4000000); R2 and R3 are DTE.
- R2 is DCE to R4; R4 is DTE.
- R4 is DCE to R3 (clock rate 4000000); R3 is DTE.

## Services

- **DHCPv4** — distribution switches serve addresses; `ip dhcp excluded-address` reserves the first ten addresses for gateways and infrastructure (this also cleared a `%DHCPD-4-PING_CONFLICT` error).
- **DHCPv6 (stateful)** — pools with the domain `YAAB.com`; `ipv6 nd managed-config-flag` on the SVIs makes hosts take addresses from DHCPv6 instead of EUI-64; pools bound with `ipv6 dhcp server`.

## Security & device access

- Privileged mode protected with `enable secret` (Type 5, MD5-hashed).
- SSH enabled, Telnet disabled, 1024-bit RSA key.
- Local user database, privilege level 15.
- MOTD banner warning unauthorized users.

## Testing & fixes

- **HSRP group mismatch** — a distribution switch had `standby 24 preempt` where the group was 23; corrected to `standby 23 preempt`.
- **IPv6 timeouts** — end-to-end IPv6 pings timed out until the PCs' IPv6 configuration was set to Automatic, enabling stateful DHCPv6 and Router Advertisements.
- **Result** — full dual-stack connectivity with successful PDU pings and routing across the whole domain.

## Original topology

![The topology in Cisco Packet Tracer](docs/topology-packet-tracer.png)

---

Yahia Bulbul — Cybersecurity Engineering student, UCAS (Gaza). Portfolio: https://ybulbul-cy.github.io/portofolio/
