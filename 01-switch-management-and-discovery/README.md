# Day 01: Switch Management and Discovery

<sub>Network Switching Labs | Cisco Packet Tracer | Beginner Level</sub>

## 1. Lab Overview

This lab focuses on understanding basic switch management and device discovery using the Cisco IOS Command-Line Interface (CLI).

The purpose is to learn how to inspect a network switch, identify its hardware and software information, examine interface status, view VLAN information, and understand how a switch learns MAC addresses.

| Category | Details |
|---|---|
| Lab Number | 01 |
| Topic | Switch Management and Discovery |
| Simulation Tool | Cisco Packet Tracer |
| Switch Model | Cisco Catalyst 2960-24TT |
| End Devices | 2 PCs |
| Difficulty | Beginner |
| Status | Completed |

## 2. Learning Objectives

By completing this lab, I aimed to:

- Understand basic Cisco switch management.
- Access the switch through its CLI.
- Identify switch hardware and IOS information.
- Inspect the running configuration.
- Check the status of switch interfaces.
- Identify configured VLANs.
- Examine the MAC address table.
- Understand the basic role of a Layer 2 switch.

## 3. Network Topology

The topology was created using Cisco Packet Tracer.

![Day 01 Network Topology](screenshots/topology.png)

### Devices Used

| Device | Model / Type | Quantity |
|---|---|---:|
| Switch | Cisco 2960-24TT | 1 |
| PC | PC-PT | 2 |
| Ethernet Cable | Copper Straight-Through | 2 |

### Network Connections

| Source Device | Destination Device |
|---|---|
| PC0 FastEthernet0 | Switch Fa0/1 |
| PC1 FastEthernet0 | Switch Fa0/2 |

## 4. Understanding Switch Management

A network switch can be managed using different methods:

| Management Method | Description |
|---|---|
| Console | Direct local access using a console connection |
| SSH | Secure remote command-line management |
| Telnet | Remote command-line management without encryption |
| Web Interface | Graphical management through a browser, where supported |

For this practical exercise, I used the Cisco IOS CLI in Packet Tracer.

## 5. Commands Practised

The following Cisco IOS commands were used to inspect the switch.

| Command | Purpose |
|---|---|
| `enable` | Enters privileged EXEC mode |
| `show version` | Displays switch model and IOS information |
| `show running-config` | Displays the active configuration |
| `show interfaces status` | Displays switch interface status |
| `show vlan brief` | Displays VLAN information |
| `show mac address-table` | Displays learned MAC addresses |

### Command 1: Enter Privileged EXEC Mode

```cisco
enable
```

This command provides access to privileged EXEC commands, including many switch inspection and configuration commands.

### Command 2: Identify the Switch

```cisco
show version
```

This command displays information such as:

- Switch model
- IOS software version
- System uptime
- Hardware and memory information

### Command 3: Inspect the Running Configuration

```cisco
show running-config
```

This command displays the currently active configuration stored in the switch's running configuration.

### Command 4: Check Interface Status

```cisco
show interfaces status
```

This command helps identify:

- Interface names
- Connection status
- VLAN assignment
- Duplex and speed information

### Command 5: View VLAN Information

```cisco
show vlan brief
```

This command displays VLAN IDs, VLAN names, status, and associated access ports.

### Command 6: View the MAC Address Table

```cisco
show mac address-table
```

This command displays MAC addresses learned by the switch and their associated VLANs and interfaces.

## 6. Important Networking Concepts

### Running Configuration vs Startup Configuration

| Running Configuration | Startup Configuration |
|---|---|
| Active configuration | Saved configuration |
| Stored in RAM | Stored in non-volatile memory |
| Changes take effect in the running device configuration | Loaded during device startup |

On Cisco IOS switches, the following command saves the running configuration:

```cisco
copy running-config startup-config
```

### MAC Address Learning

A Layer 2 switch learns MAC addresses by examining the source MAC address of incoming Ethernet frames.

It maintains a MAC address table to determine which switch port should receive frames destined for known MAC addresses.

### VLAN 1

VLAN 1 is the default VLAN on many Cisco Catalyst switches.

In this introductory lab, the VLAN information was inspected without changing the VLAN configuration.

## 7. Practical Verification

The following commands were used for device inspection:

```cisco
show version
show running-config
show interfaces status
show vlan brief
show mac address-table
```

Actual command outputs and screenshots should be documented in the lab's screenshots directory.

## 8. Screenshots and Evidence

The following evidence can be included to demonstrate the practical work:

| Screenshot | Description |
|---|---|
| `topology.png` | Completed Packet Tracer topology |
| `show-version.png` | Switch hardware and IOS information |
| `interface-status.png` | Switch interface status |
| `vlan-brief.png` | VLAN information |
| `mac-address-table.png` | Learned MAC addresses |

## 9. Key Learnings

Through this lab, I learned:

1. How to access and navigate the Cisco IOS CLI.
2. How to identify a switch model and software version.
3. How to inspect active switch configurations.
4. How to examine switch interface status.
5. How to view VLAN assignments.
6. How switches learn and maintain MAC address information.
7. The difference between running and startup configurations.

## 10. Conclusion

This lab provided a foundation for understanding Cisco switch management and discovery.

I practised inspecting switch hardware, software, interface status, VLAN information, and MAC address learning using Cisco IOS commands.

Understanding these basic operations is essential before moving into VLAN configuration, access and trunk ports, inter-VLAN routing, switch security, and network troubleshooting.

## 11. Next Lab

**Day 02: VLAN Creation and Port Assignment**

The next lab will focus on creating VLANs, assigning switch ports, verifying VLAN membership, and testing connectivity between devices in the same and different VLANs.

---

**Learning Approach:** Understand → Configure → Verify → Troubleshoot → Document

**Project:** [Network Switching Labs](https://github.com/logiclinguist8989/network-switching-labs)
