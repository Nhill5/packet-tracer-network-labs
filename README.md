# Packet Tracer Network Labs

> 🚧 **Work in progress:** I'm still building on this project. More analysis, results and write-ups are coming at the end of the Fall 2026 semester.

Hands-on networking labs I built in **Cisco Packet Tracer** for my Computer Networks course at Hampton University (CSC 571, Fall 2026). Each lab has the finished `.pkt` file, screenshots of the working network, and a short write-up of how it works and what I verified.

| Lab | What I built | Skills |
|---|---|---|
| [Lab 2: Interconnecting LANs](lab2-interconnected-lans/) | Three department LANs joined by three Cisco routers over serial links, with static routing and end-to-end testing | IP subnetting, default gateways, static routes, `show ip route`, `ping`/`tracert`, Simulation-mode packet tracing (Ethernet II → HDLC → Ethernet II, TTL) |
| [Lab 3: Virtual Smart Home Network](lab3-virtual-smart-network/) | A wireless IoT network: gateway, laptop controller, motion sensor, lamp, fan, smart door and camera, with an automation rule and failure testing | WPA2/AES Wi-Fi, DHCP, IoT device registration, automation rules, security and reliability testing |

## What this shows

- I can design and address a multi-subnet network and make it route.
- I check my work with evidence (routing tables, traceroute, TTL values, packet-level PDU details), not just "the ping worked."
- I test failure cases on purpose (wrong Wi-Fi password, gateway powered off) and can explain the single points of failure.

## Open the files

Install [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer) (free with a Cisco Networking Academy account) and open the `.pkt` files in each lab's `pkt/` folder. Switch to *Simulation* mode and use *Capture/Forward* to step through packets.

## What I learned

- Why each LAN needs its own network address: routers route on the network portion, and a host on the wrong subnet would ARP for a remote address instead of using its gateway.
- What actually changes at each hop: **Layer 2 headers are rewritten at every router, while the IP addresses stay the same and only the TTL drops by one.**
- Routers only know directly connected networks until you give them routes, so static routes (or a routing protocol) are required for anything remote.
- A single router or gateway in the path is a **single point of failure**, and I saw this directly in testing.
- IoT networks add a registration/management layer (the gateway) on top of normal Wi-Fi and DHCP, and the gateway is both the convenience and the risk.

*Course lab work; the lab instructions belong to the course and are not reproduced here.*
