# Lab 2: Connecting Multiple LANs

## Goal

Join three departmental LANs with routers so that any PC can reach any other, then prove it and trace how a packet changes at each hop.

## Design

| LAN | Network | Router (default gateway) |
|---|---|---|
| Administration | `192.168.10.0/24` (gateway `192.168.10.1` on R0) | R0 |
| Academic Services | `192.168.20.0/24` | R1 |
| Information Technology | `192.168.30.0/24` | R2 |

- Each LAN: two PCs and a 2960 switch, connected to a 2911 router.
- Routers are chained **R0 – R1 – R2** over serial links in `10.0.0.x` point-to-point networks (HDLC encapsulation).
- No routing protocol: **static routes** on each router point to the next hop for each remote LAN.

![topology](images/topology.png)

## Verification

**Routing tables** (`show ip route`): before adding static routes, each router had only connected (`C`) and local (`L`) entries and could not reach remote LANs; after adding the static routes, all three LANs were reachable.

**Cross-LAN pings from PC0:**

![pings](images/cross-lan-pings.png)

One ping to `192.168.30.11` timed out at first (typical while ARP resolves on the first packet); after that, replies come back with `TTL=126` (two routers) or `TTL=125` (three routers).

**Traceroute PC0 → PC4:**

| Hop | Address | Device |
|---|---|---|
| 1 | 192.168.10.1 | R0 (PC0's default gateway) |
| 2 | 10.0.0.2 | R1 Serial0/3/0 |
| 3 | 10.0.0.6 | R2 Serial0/3/0 |
| 4 | 192.168.30.10 | PC4 (destination) |

![tracert](images/tracert.png)

## Simulation mode: what changes at each hop

I stepped a ping from PC0 to PC5 through the network and inspected the inbound and outbound PDU at each router:

| Point | Layer 2 | IP TTL |
|---|---|---|
| PC0 → R0 | Ethernet II | 255 |
| R0 → R1 | **HDLC** (serial, no MAC addresses) | 254 |
| R1 → R2 | HDLC | 253 |
| R2 → PC5 | **Ethernet II** (new frame, R2's MAC to PC5) | 252 |

The source IP (`192.168.10.10`) and destination IP (`192.168.30.11`) stayed the same end to end. Only the Layer 2 framing was rebuilt at each router, and TTL went down by one.

![sim](images/pdu-on-serial-link.png)
![events](images/simulation-event-list.png)

## Design notes and failure analysis

- **Single point of failure:** R1 is the only path between R0 and R2, and the Academic Services LAN's gateway also lives on R1. If R1 failed, inter-LAN traffic would stop; PCs would still talk within their own LAN through the switch. A redundant R0–R2 link plus a dynamic routing protocol (e.g., OSPF) would let traffic reroute.
- **Classification:** one organization's departments in one area is best described as a **CAN** (campus area network). The serial links are the kind normally used for WAN connections, so the same design over leased lines between cities would be a WAN.

## Files

- [`pkt/Lab2_InterconnectedLANs.pkt`](pkt/Lab2_InterconnectedLANs.pkt) – the Packet Tracer project
