# Network Switching Labs

**A Practical Network Engineering Learning Journey**

![Networking](https://img.shields.io/badge/Domain-Network%20Engineering-blue)
![Cisco](https://img.shields.io/badge/Platform-Cisco%20Packet%20Tracer-049fd9)
![Learning](https://img.shields.io/badge/Progress-In%20Progress-orange)
![Labs](https://img.shields.io/badge/Completed-1%20Lab-success)

## About This Repository

Welcome to my **Network Switching Labs** repository!

This project documents my hands-on learning journey in computer networking, focusing on Layer 2 switching, VLANs, network segmentation, switching protocols, and enterprise network infrastructure.

I use Cisco Packet Tracer to design network topologies, configure switches, test connectivity, troubleshoot problems, and document my practical findings.

My goal is to develop strong practical networking skills and build a foundation for a career in **Network Engineering and Network Security Engineering**.

The repository will gradually include Cisco IOS configurations, network topology diagrams, Packet Tracer project files, screenshots, troubleshooting exercises, and multi-vendor switching concepts.

---

## Learning Objectives

Through these labs, I aim to develop practical skills in:

- Switch management and device discovery.
- VLAN creation and port assignment.
- Access and trunk port configuration.
- IEEE 802.1Q VLAN tagging.
- Tagged and untagged VLAN traffic.
- PVID configuration and VLAN membership.
- Inter-VLAN routing.
- Switch configuration backup and restoration.
- Port security and Spanning Tree Protocol.
- Network troubleshooting and verification.
- Enterprise switching design and implementation.
- Multi-vendor switching environments.

---

## Lab Environment

| Component | Tools / Technologies |
|---|---|
| Network Simulator | Cisco Packet Tracer |
| Switching Platform | Cisco Catalyst (simulated) |
| Command Interface | Cisco IOS CLI |
| Network Protocols | Ethernet, VLAN, IEEE 802.1Q, STP |
| Documentation | Markdown |
| Version Control | Git and GitHub |
| Future Practice | Physical managed switches |

**Note:** The primary environment is Cisco Packet Tracer. Physical device testing and other vendor platforms will be documented separately when performed.

---

## Learning Roadmap & Progress

The following roadmap is organized into practical daily labs.

### Phase 1 — Switching Fundamentals

| Day | Lab Topic | Status |
|---|---|---|
| 01 | Switch Management and Discovery | ✅ Completed |
| 02 | VLAN Creation and Port Assignment | ⏳ Planned |
| 03 | Access and Trunk Port Configuration | ⏳ Planned |
| 04 | Tagged, Untagged VLANs and PVID | ⏳ Planned |
| 05 | Inter-VLAN Routing | ⏳ Planned |
| 06 | Configuration Backup and Saving | ⏳ Planned |
| 07 | Port Security and Spanning Tree Protocol | ⏳ Planned |

### Phase 2 — Switching and Troubleshooting

| Day | Lab Topic | Status |
|---|---|---|
| 08 | Switching Troubleshooting Fundamentals | ⏳ Planned |
| 09 | VLAN Connectivity Troubleshooting | ⏳ Planned |
| 10 | Trunk and Native VLAN Troubleshooting | ⏳ Planned |
| 11 | EtherChannel and Link Aggregation | ⏳ Planned |
| 12 | Rapid Spanning Tree Protocol (RSTP) | ⏳ Planned |
| 13 | DHCP Snooping and Dynamic ARP Inspection | ⏳ Planned |
| 14 | Enterprise Switching Mini Project | ⏳ Planned |

*Progress is updated as each lab is practically completed and documented.*

---

## Completed Labs

### Day 01 — Switch Management and Discovery

**Status:** Completed  
**Difficulty:** Beginner  
**Platform:** Cisco Packet Tracer

**Objective:** Learn how to inspect and understand a Cisco switch using basic IOS commands.

**Lab topology:**
- 1 × Cisco Catalyst 2960 switch
- 2 × PCs
- Ethernet connections

**Commands practiced:**

```cisco
enable
show version
show running-config
show interfaces status
show vlan brief
show mac address-table
```

**Key learning outcomes:**

- Accessing privileged EXEC mode.
- Identifying switch hardware and IOS information.
- Inspecting the running configuration.
- Checking interface status.
- Understanding default VLAN membership.
- Examining the MAC address table.
- Understanding how switches learn MAC addresses.

**Lab documentation and files:**

[Open Day 01 — Switch Management and Discovery](./01-switch-management-and-discovery/README.md)

---

## Repository Structure

```text
network-switching-labs/
│
├── README.md
│
├── 01-switch-management-and-discovery/
│   ├── README.md
│   ├── packet-tracer/
│   │   └── day-01.pkt
│   └── screenshots/
│       └── topology.png
│
├── 02-vlan-creation-and-port-assignment/
├── 03-access-and-trunk-ports/
├── 04-tagged-untagged-and-pvid/
├── 05-inter-vlan-routing/
├── 06-configuration-backup-and-saving/
├── 07-port-security-and-stp/
│
├── 08-switching-troubleshooting/
├── 09-vlan-troubleshooting/
├── 10-trunk-troubleshooting/
├── 11-etherchannel/
├── 12-rapid-spanning-tree/
├── 13-network-security-features/
├── 14-enterprise-switching-project/
│
├── vendor-guides/
│   ├── cisco/
│   ├── tp-link/
│   ├── d-link/
│   └── netgear/
│
├── troubleshooting/
│
└── resources/
```

*The structure above represents the planned organization. Directories for future labs will be added as the project progresses.*

---

## Documentation Standards

Each completed lab will include the following wherever applicable:

| Documentation | Description |
|---|---|
| README.md | Lab overview, objectives, and explanations |
| Topology Diagram | Network design and device connections |
| Configuration | Commands and configuration steps |
| Screenshots | Evidence of practical implementation |
| Verification | Command outputs and connectivity tests |
| Troubleshooting | Problems encountered and solutions |
| Packet Tracer File | `.pkt` simulation project |

### My Lab Workflow

Every lab follows this process:

1. **Understand** — Study the networking concept.
2. **Design** — Create the network topology.
3. **Configure** — Apply the necessary configurations.
4. **Verify** — Test connectivity and inspect command outputs.
5. **Troubleshoot** — Identify and resolve problems.
6. **Document** — Record configurations, evidence, and lessons learned.

---

## Multi-Vendor Switching

After developing a strong foundation with Cisco IOS, I plan to explore equivalent switching concepts across different manufacturers.

| Vendor | Areas of Exploration |
|---|---|
| Cisco | IOS CLI, VLANs, trunking, STP |
| TP-Link | Managed switch configuration, VLANs, PVID |
| D-Link | VLAN membership, tagged and untagged ports |
| Netgear | Managed switching and network segmentation |

Command syntax, features, and configuration methods may differ depending on the device model and firmware.

---

## Future Projects

After completing the foundational labs, I plan to work on more advanced networking scenarios:

- Enterprise VLAN segmentation.
- Inter-VLAN routing using Layer 3 switches.
- Redundant switching architecture.
- EtherChannel implementation.
- STP and RSTP optimization.
- DHCP Snooping and Dynamic ARP Inspection.
- Switch hardening and port security.
- Enterprise network troubleshooting.
- Multi-vendor network configuration.

---

## Tools & Technologies

- Cisco Packet Tracer
- Cisco IOS CLI
- Ethernet Switching
- VLAN and 802.1Q
- Spanning Tree Protocol
- Git and GitHub
- TP-Link, D-Link and Netgear managed switches (future practice)

---

## Disclaimer

This repository is intended for educational purposes and authorized networking environments.

All configurations and experiments are performed in simulated environments or on physical devices where permission has been granted. Commands and available features may vary according to hardware models, software versions, and vendor implementations.

---

## Author

**Ayush Hamal**

B.Tech.Ed. Information Technology Student | Networking Enthusiast | Cybersecurity Learner

- GitHub: [@logiclinguist8989](https://github.com/logiclinguist8989)
- Portfolio: [ayushhamal.com.np](https://ayushhamal.com.np)
- LinkedIn: [Ayush Hamal](https://www.linkedin.com/in/ayush-hamal-623b4127b/)

---

**Learning by doing. Configuring, testing, troubleshooting, and building real-world networking skills one lab at a time.**
