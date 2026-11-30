# Cisco Networking Labs

Academic computer networking labs developed using Cisco Packet Tracer at UNAM – FES Aragón. This collection covers IPv4 addressing, LAN switching, router configuration, static routing, subnetting and basic device administration.

## Labs

| Practice | Project | Routers | Switches | PCs | Links |
| --- | --- | --- | --- | --- | --- |
| 04 | [LAN Switching & Basic Router Configuration](04-lan-switching-router-configuration/) | 1 | 1 | 9 | 9 |
| 05 | [Static Routing in a Router Ring](05-static-routing-ring/) | 3 | 3 | 6 | 12 |
| 06 | [IPv4 Subnetting & Device Administration](06-subnetting-console-telnet/) | 1 | 1 | 3 | 5 |

Each lab includes its original simulation (renamed), a topology diagram, device inventory, IPv4 addressing and suggested verification steps. The diagrams and tables are based on the saved files, not reconstructed from generic exercises. Device counts exclude power distribution equipment.

## Tools and concepts

- Cisco Packet Tracer 8.2.2 (saved version: 8.2.2.0400)
- Cisco IOS CLI, IPv4, subnet masks and default gateways
- Ethernet switching, serial WAN links, static routing
- Console access and legacy Telnet administration in a simulated environment
- Connectivity verification with ping, traceroute and IOS show commands

## Run the labs

1. Install Cisco Packet Tracer from [Cisco Networking Academy](https://www.netacad.com/). Use version 8.2.2 or a compatible newer release.
2. Clone or download this repository.
3. Open the `.pkt` file of the desired lab with **File > Open**.
4. Follow the verification steps in its README. Use **Simulation** mode to inspect packet flows.

```bash
git clone https://github.com/AdrianSantos17/cisco-networking-labs.git
cd cisco-networking-labs
```

## Academic context

- Computer Engineering – UNAM, FES Aragón
- Computer Networks coursework, 2026
- Portfolio: [AdrianSantos17](https://github.com/AdrianSantos17)

## Verification and privacy

The three binary simulations are unchanged from the source archive. Their contents were inspected offline and their topology documented. Live connectivity and GUI compatibility have not been tested. See [verification and publication notes](docs/verification.md) before publishing. The original simulations contain academic identifying notes and practice 06 contains lab credentials; **keep this repository private until these have been reviewed and removed or replaced as appropriate.** Do not use Telnet or the saved lab credentials in production.

Cisco Packet Tracer is proprietary software and is not redistributed here. No license for the coursework has been assigned.
