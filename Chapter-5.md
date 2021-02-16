# Chapter 5: Interconnecting the LANs

**5-1 Introduction:**

- Campus network
  - A collection of two or more interconnected LANs in a limited geographic area

**5-2 The Network Bridge:**

- Bridge
  - A networking device that uses MAC address information to forward data and interconnect LANs
- Bridge table
  - A list of MAC address and port locations for hosts connected to the bridge ports
- Association
  - An indication that the destination address is for a networking device connected to one of the ports on a bridge
- Broadcast
  - A data transmission sent to all connected devices
- ARP
  - Stands for address resolution protocol
- Broadcast storm
  - Excessive amounts of broadcasts
- Network slowdown
  - Degraded network performance
- ARP cache
  - Temporary storage of MAC address recently contacted
- ARP table
  - Another name for the ARP cache
- Transparent bridge
  - A bridge that interconnects two LANs running the same type of protocol
- Translation bridge
  - A bridge that is used to interconnect two LANs that are operating two different networking protocols
- Layer 2 switch
  - An improved network technology that provides a direct data connection for network devices in a LAN
- Multiport bridge
  - Another name for a layer 2 switch
- Multicast
  - A situation in which messages are sent to a specific group of hosts on a network
- Managed switches
  - A switch that allows a network administrator to monitor, configure, and manage select network features
- CNA
  - Stands for Cisco Network Assistant
  - A management software tool from Cisco that simplifies switch configuration and troubleshooting
- Dynamic assignment
  - A process in which MAC addresses are assigned to a port when a host is connected
- Static assignment
  - A process in which a MAC address has been manually assigned to a switch port
- Secure address
  - An address with which a switch port automatically disables itself if a device with a different MAC address connects to the port
- Aging time
  - The length of time a MAC address remains assigned to a port
- Isolating the collision domains
  - Breaking a network into segments, where a segment is a portion of the network where the data traffic from one part of the network is isolated from the other networking devices
- CAM
  - Stands for content addressable memory
  - A table of MAC addresses and port mapping that a switch uses to identify connected networking devices
- Flooding
  - The term used to describe what happens when a switch doesn't have the destination MAC address stored in CAM and transmits a packet out all switch ports except for the port where the packet was received
- Broadcast domain
  - An area in which any network broadcast sent over the network is seen by all networking devices
- Store-and-forward
  - A mode in which an entire frame of data is received before any decision is made regarding forwarding the data packet to its destination
- Switch latency
  - The length of time a data packet takes from the time it enters a switch until it exits
- Cut-through
  - A mode in which a data packet is forwarded to the destination as soon as the destination MAC address has been read
- Adaptive cut-through
  - This mode is a combination of the store-and-forward and cut-through modes
- Error threshold
  - The point at which the number of errors in the data packets has reached a threshold, and the switch changes from cut-through mode to store-and-forward mode
- MLS
  - Stands for multilayer switch
  - A switch that operates at layer 2 but functions at the higher layers
- Wire speed routing
  - A situation in which data packets are processed as quickly as they arrive

**5-4 The Router:**

- Network address
  - Another name for a layer 3 address
- Logical address
  - The IP address location of a network and the address location of a host in a network
- Router interface
  - The physical connection where a router connects to a network
- Media converter
  - A device used to adapt a layer 1 (physical layer) technology to another layer 1 technology

**5-5 Interconnecting LANs with the Router:**

- Enterprise network
  - The network used by a large company
- FastEthernet port (FAo/0, FAo/1, FAo/2, ...)
  - FastEthernet ports on a router
- Serial port (So/0, So/1, So/2, ...)
  - The serial ports on a router
- Routing table
  - A table that keeps track of the routes to use for forwarding data to its destination
- Gateway
  - A networking device that enables hosts in a LAN to connect to networks (and hosts) outside the LAN

**5-6 Configuring the Network Interface: Auto-Negotiation:**

- Auto-negotiation
  - A protocol used by interconnected electronic devices to negotiate a link speed
- FLP
  - Stands for fast link pulse
  - A burst that carries configuration information between each end of a data link
- Half-duplex
  - A mode in which a communications device can transmit or receive, but not both at the same time
- RS-232
  - A serial communications port
- DB-9
  - A 9-pin connector
- DB-25
  - A 25-pin connector
- Console cable
  - A cable that connects a router's console port to a computer's serial port
- (COM1, COM2, ...)
  - The computer's serial communication ports
- Rollover cable
  - A cable with the signals reversed at each end