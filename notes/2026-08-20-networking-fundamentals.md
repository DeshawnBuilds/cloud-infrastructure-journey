# Study Notes — Networking Fundamentals

**Date:** 2026-08-20
**Course:** CompTIA Tech+ (Vegas PBS / ed2go)
**Status:** In progress — Phase 1 (Core IT)

## Topics covered

TCP/IP, packets, IPv4/IPv6, subnet masks, Network ID vs. Host ID, DHCP, DNS, ARP, MAC addresses, ports, TCP vs. IP, APIPA, email protocols, secure file transfer, SSH, ICMP, and basic troubleshooting scenarios.

## Core concepts

- **TCP** = reliable delivery. Tracks data pieces, acknowledgments, retransmission, and ordering.
- **IP** = addressing/routing — determines where data needs to go.
- **IPv4** = 32-bit, dotted decimal addressing.
- **IPv6** = 128-bit, hexadecimal addressing with colons; created mainly because IPv4 address space is limited.
- **Subnetting example:** /24 means the first 24 bits identify the network portion. With a typical 255.255.255.0 mask, the first three octets are network, the last octet is host.
- **MAC address** = hardware/network-interface identity.
- **ARP** = resolves a local IPv4 address to a MAC address.
- **NAT** = translates private/internal addresses when devices communicate outside the local network.
- **NIC/network adapter** = hardware that lets a computer connect to a network.
- **UTP** = common Ethernet cable; **RJ-45** = the connector on the end.

## Network hardware

- **Switch** — connects wired devices on the LAN
- **Access point** — wireless entry point into the LAN
- **Router** — moves traffic between networks
- **Modem** — connects toward the ISP
- **Firewall** — filters allowed/blocked traffic

## Wireless concepts

- 2.4 GHz = longer range; 5 GHz = higher speed/less interference, shorter range; 6 GHz = newer, high-speed band
- 802.11n = 2.4 or 5 GHz; 802.11ac = 5 GHz; 802.11ax = newer/faster
- Attenuation = signal weakening
- Directional vs. omnidirectional antennas
- Beamforming = focusing signal toward a connected device
- Site survey = checking coverage, interference, dead zones
- PSK = shared Wi-Fi password; enterprise authentication = individual credentials
- Captive portal = webpage shown after connecting; open network = no authentication
- WEP/WPA = older/insecure; WPA2/WPA3 = secure choices
- Backward compatibility = newer equipment can support older devices, though the old device itself doesn't get faster

## Terms flagged for extra attention

Bandwidth vs. latency, NAT, NIC, RJ-45/UTP, MIMO, backbone, bridge, CAN/MAN/WAN, channels, DSL/fiber/FWA, Zigbee/Z-Wave, and the TCP/IP model.

## Study method note

Going forward, the default method is: explain the concept → real-life/physical scenario → why it matters → identify the exam clue → quiz only when a concept is genuinely easy to confuse. Not every concept needs to become question-after-question.

## Next step

Move into Objective 3.5 (Artificial Intelligence).
