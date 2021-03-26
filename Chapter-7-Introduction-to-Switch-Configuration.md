# Chapter 7 - Introduction to Switch Configuration

**7-2 Introduction to VLANs:**
- VLANs
  - Stands for virtual LANs
  - A group of host computers and servers that are configured as if they are in the same LAN even if they reside across routers in separate LANs
- Port-Based VLAN
  - A VLAN in which host computers connected to specific ports on a switch are assigned to a specific VLAN
- Tag-Based VLAN
  - AVLAN in which the VLAN ID is based on 802.1Q
- Protocol-Based VLAN
  - A VLAN in which connection to ports is based on the protocol being used
- Static VLAN
  - Basically, a port-based VLAN
- Dynamic VLAN
  - A VLAN in which ports are assigned based on either the computer's MAC address or the username of the client logged on to the computer

**7-3 Introduction to Switch Configuration:**
- configure terminal (conf t)
  - A command to enter a switch's terminal configuration mode
- switch#
  - The prompt for a switch's privileged EXEC mode
- Switch(config)#
  - The prompt for a switch's terminal configuration mode
- Switch(config-line)#
  - A prompt that indicates that you are in the switch's line configuration mode

**7-4 Spanning-Tree Protocol:**
- Spanning-Tree Protocol (STP)
  - A link management protocol that prevents looping and controls data flow over possible redundant data paths
- Bride Protocol Data Unit (BPDU)
  - Used by switches to share information with other switches that are participating in the Spanning Tree Protocol
- Configuration BPDU
  - A BPDU that switched use to elect the root switch
- Topology Change Notification (TCN)
  - A packet used to indicate that there has been a change in the switch
- Topology Change Notification Acknowledgement (TCA)
  - An acknowledgement from another switch that the TCN has been received

**7-5 Network Management:**
- SNMP (SNMPv1)
  - Simple Network Management Protocol (version 1)
- SNMPv2
  - Simple Network Management Protocol (version 2)
- SNMPv3
  - Simple Network Management Protocol (version 3)
- Management information Base (MIB)
  - A collection of standard objects that are used to obtain configuration parameters nd performance data on a networking device

**7-6 Power Over Ethernet:**
- Power over Ethernet (PoE)
  - Technology developed to supply power over network cabling (CAT5 or better)
- PD
  - Powered device
- PSE
  - Power sourcing equipment
- Endpoint PSE
  - A PoE switch such as the source port on an Ethernet switch that connects to the PD
- Midspan (Midpoint) PSE
  - A PoE switch that is used to provide power to a PD when a powered Ethernet port is not available
- Resistive Power Discovery
  - The process of looking for devices that support PoE and have a25kΩ resistor connected between the transmit and receive pairs
- PoE+
  - A new version of PoE
  - Based on IEEE 802.3at

**7-7 Switch Security:**
- 802.1x
  - An IEEE standard protocol for access control and authentication
  - Also called dot1x
- Switch Port Security (Port Security)
  - Switch commands used to restrict a port's ingress traffic by limiting the MAC addresses that are allowed to send traffic into the port
- BPDU guard
  - An option that is used to prevent STP PortFast from receiving any BPDU message to modify the spanning-tree topology
- Root guard
  - An STP feature that allows participation in spanning-tree and BPDU messages as long as the attached device does not attempt to become the root bridge