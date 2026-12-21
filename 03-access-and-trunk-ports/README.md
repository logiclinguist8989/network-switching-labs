Here is a Day 3 `README.md` that matches the structure, folder layout (`packet-tracer/`, `screenshots/`, `README.md`), and tone of your `logiclinguist8989/network-switching-labs` repository (specifically `01-switch-management-and-discovery/`), while incorporating your Day 3 lab details and screenshots (`topology.png`, `vlan-trunk-verify-1.png`, `vlan-trunk-verify-2.png`)[cite: 2, 3, 4].

```markdown
# Day 03: Access and Trunk Ports, VLAN Configuration
Network Switching Labs | Cisco Packet Tracer | Beginner Level

## 1. Lab Overview
This lab focuses on configuring two VLANs, assigning switch ports as access ports, configuring an IEEE 802.1Q trunk link between two Cisco Catalyst 2960-24TT switches (`S1` and `S2`)[cite: 2, 3], and verifying Layer 2 connectivity and isolation in Cisco Packet Tracer.

| Category | Details |
| :--- | :--- |
| **Lab Number** | 03 |
| **Topic** | Access and Trunk Ports, VLAN Configuration |
| **Simulation Tool** | Cisco Packet Tracer |
| **Switch Model** | Cisco Catalyst 2960-24TT (`S1`, `S2`)[cite: 2, 3] |
| **End Devices** | 4 PCs (`PC1`, `PC2`, `PC3`, `PC4`)[cite: 2, 3] |
| **Difficulty** | Beginner |
| **Status** | Completed |

## 2. Learning Objectives
By completing this lab, I aimed to:
- Create and name two VLANs (`VLAN 10 - Sales` and `VLAN 20 - IT`) on both switches.
- Configure end-device ports as static access ports.
- Configure the inter-switch link (`Gig0/1`) as an 802.1Q trunk allowing VLANs `10` and `20`.
- Verify VLAN membership and trunk operational status on both switches.
- Test same-VLAN (across trunk) and cross-VLAN (isolated) connectivity using `ping`.

## 3. Network Topology
The topology was created using Cisco Packet Tracer.

![Day 03 Network Topology](screenshots/topology.png)[cite: 3]

### Devices Used
| Device | Model / Type | Quantity |
| :--- | :--- | :---: |
| **Switch** | Cisco 2960-24TT (`S1`, `S2`)[cite: 2, 3] | 2 |
| **PC** | PC-PT (`PC1`–`PC4`)[cite: 2, 3] | 4 |
| **Ethernet Cable** | Copper Straight-Through / Inter-switch Trunk Link | As required |

### Addressing and Port Assignments
| Device | Switch | Port | Mode | VLAN | IP Address | Subnet Mask |
| :--- | :--- | :--- | :--- | :---: | :--- | :--- |
| **PC1** | `S1`[cite: 2, 3] | `Fa0/1` | Access | 10 (Sales) | `192.168.10.1` | `255.255.255.0` |
| **PC2** | `S2`[cite: 2, 3] | `Fa0/1` | Access | 10 (Sales) | `192.168.10.2` | `255.255.255.0` |
| **PC3** | `S1`[cite: 2, 3] | `Fa0/2` | Access | 20 (IT) | `192.168.20.1` | `255.255.255.0` |
| **PC4** | `S2`[cite: 2, 3] | `Fa0/2` | Access | 20 (IT) | `192.168.20.2` | `255.255.255.0` |

### Inter-Switch Trunk Connection
| Source Device | Source Port | Destination Device | Destination Port | Link Type |
| :--- | :--- | :--- | :--- | :--- |
| `S1`[cite: 2, 3] | `Gig0/1` | `S2`[cite: 2, 3] | `Gig0/1` | 802.1Q Trunk (Allowed VLANs: `10,20`) |

## 4. Key Networking Concepts
- **Access Ports:** Switch ports assigned to a single VLAN for end devices (PCs), carrying untagged frames.
- **Trunk Ports:** Switch-to-switch links carrying traffic for multiple VLANs using IEEE 802.1Q tagging.
- **Allowed VLAN List:** Restricts which VLANs are permitted across a trunk (`switchport trunk allowed vlan 10,20`).
- **Layer 2 Isolation:** Devices in different VLANs and subnets cannot communicate directly through Layer 2 switches without inter-VLAN routing (such as Router-on-a-Stick or a Layer 3 switch).

## 5. Commands Practised
Run the following commands in CLI on both `S1` and `S2`[cite: 2, 3]:

```cisco
enable
configure terminal

vlan 10
 name Sales
vlan 20
 name IT
exit

interface range fa0/1 - 2
 switchport mode access
exit

interface fa0/1
 switchport access vlan 10

interface fa0/2
 switchport access vlan 20

interface gig0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
end
write memory
```

## 6. Practical Verification
Verify both switches independently using:

```cisco
show vlan brief
show interfaces trunk
```

### Verification Screenshots
- **Switch Verification 1:** ![VLAN and Trunk Verification 1](screenshots/vlan-trunk-verify-1.png)[cite: 4]
- **Switch Verification 2:** ![VLAN and Trunk Verification 2](screenshots/vlan-trunk-verify-2.png)[cite: 4]

### Connectivity Tests (PC Command Prompt)
| Source | Destination | Test Type | Expected Result |
| :--- | :--- | :--- | :--- |
| `PC1` (`192.168.10.1`) | `PC2` (`192.168.10.2`) | Same VLAN (across trunk) | Success |
| `PC3` (`192.168.20.1`) | `PC4` (`192.168.20.2`) | Same VLAN (across trunk) | Success |
| `PC1` (`192.168.10.1`) | `PC3` (`192.168.20.1`) | Cross-VLAN (isolated) | Fail (`Request timed out`) |
| `PC2` (`192.168.10.2`) | `PC4` (`192.168.20.2`) | Cross-VLAN (isolated) | Fail (`Request timed out`) |

## 7. Repository Structure
```text
03-access-and-trunk-ports/
├── packet-tracer/
│   └── day3-vlans-trunking.pkt
├── screenshots/
│   ├── topology.png
│   ├── vlan-trunk-verify-1.png
│   └── vlan-trunk-verify-2.png
└── README.md
```

## 8. Key Learnings
- Configured multiple VLANs and mapped access ports on two switches.
- Verified 802.1Q trunking on both ends of `Gig0/1`.
- Confirmed that hosts in the same VLAN communicate across switches while hosts in different VLANs remain isolated at Layer 2.

## 9. Conclusion
This lab reinforced practical VLAN segmentation, access/trunk port configuration, dual-switch verification, and ICMP connectivity testing in Cisco Packet Tracer.

Project: Network Switching Labs
```

### Quick Upload Note for GitHub
* Keep the exact folder casing (`screenshots/` and lowercase `.png` extensions) so GitHub renders every image.
* If your `.pkt` file is currently in the lab root instead of `packet-tracer/`, either move it into `packet-tracer/` or update the path in Section 7.
