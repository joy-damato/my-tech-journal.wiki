# Chapter 9 - Routing Protocols

**9-2 Static Routing:**
- Static routing
  - A data traffic route that has been manually entered into either a router's or a computer's routing table
- netstat -r
  - The command used to obtain the routing table for a host PC computer
- route print
  - A command that produces the same displayed result as netstat -r
- Loopback
  - A mechanism by which data is routed directly back to the source
- IP route
  - The router configuration command for manually setting the next hop IP address
- Variable-length subnet masking (VLSM)
  - A process in which routes can be configured using different subnet masks
- show IP route (sh IP route)
  - The command that displays the routes and the routing address entry into the routing table
- Routing table code S
  - The router code for a static route
- Routing table code C
  - The router code for specifying a directly connected network
- Gateway of last resort
  - The IP address of the router in a network where data packets with unknown routes should be forwarded
- Show IP route static (sh IP route static)
  - The command that limits the routes displayed to only static ones
- show running-config (sh run)
  - The command that displays the router's running configuration
- show startup-config (sh start)
  - The command that displays the router's startup configuration
- copy running-configuration startup-configuration (copy run start)
  - The command for copying the running-configuration to the startup configuration
- write memory (wr m)
  - The command that saves configuration changes to memory
  - This is the same as issuing the copy run start command, which is the command most commonly used for saving configuration

Summary of Commands used to Configure Static Routing
| Command | Description |
| ------- | ----------- |
| IP route | Used to specify the destination IP address, the subnet mask, and the next hop IP address |
| show IP route | Displays the IP routes listed in the routing table |
| show IP route static | Displays only the static IP routes listed in the routing table |
| show running-configuration | Displays the router's running configuration |
| show startup-configuration | Displays the router's saved configuration in NVRAM |
| write memory | Copies the current router changes to memory (NVRAM) |
| copy run start | Copies the current router changes to memory (NVRAM) |

**9-3 Dynamic Routing Protocols:**
- Dynamic routing protocols
  - Protocols that dynamically update a routing table to account for loss or changes in routes or changes in data traffic

Four key issues associated with dynamic routing protocols:
- Path determination
  - A procedure in the protocol that is used to determine the best route
- Metric
  - A numeric measure assigned to a route that can be used to rank routes from best to worst; the smaller the number, the better
- Convergence
  - Occurs when a router obtains a clear view of the routes in a network
  - The time it takes for the router to obtain a clear view is called the convergence time
- Load balancing
  - A procedure in a protocol that enables routers to use any of the multiple data paths available from multiple routers to reach the destination
  - The purpose is to distribute data traffic across multiple links or routers, thereby improving the reliability of a route
- Administrative distance
  - A feature used by routers to select the best path when more than one path is available

Examples of route metrics:
- Hop count
  - The number of routers the data packet must pass through to reach the destination network
- Reliability
  - A measure of the reliability of the link, typically in terms of the number of errors
- Bandwidth
  - The data capacity of the networking link
- Delay
  - The time it takes for a data packet to travel from source to destination
- Cost
  - A value assigned by a routing protocol or a network administrator to a link or an interface
  - Typically, the value is based on the referenced bandwidth
- Load
  - The network activity on a link or router
- Ticks
  - The measured delay time in terms of clock ticks, where each tick is approximately 55 milliseconds
- Latency
  - A measure of how much time it takes for a data packet to get from the input into a network to its output
  - Results in poor throughput in a computer network and should be minimized

**9-4 Distance Vector Protocols:**
- Distance vector protocol
  - A routing algorithm that periodically sends the entire routing table to its neighboring or adjacent router
- RIP
  - Routing Information Protocol
- Routing Loop
  - A situation in which data is forwarded back to the router that sent the data packets

**9-5 Configuring RIP and RIP V2:**
- Advertise
  - To share route information
- Class Network Address
  - The network portion of an IP address
  - Based on the class of the network
- Classful addressing
  - Addressing that requires the network portion of a particular network address
- Contiguous networks
  - Networks and routes that have the same class network address
- Show IP protocol (sh IP protocol)
  - The command that displays the routing protocol running on the router

**9-6 Link State Protocols:**
- Link state protocol
  - A type of protocol that establishes a relationship with a neighboring router and uses router advertisements to build routing tables
- OSPF
  - Open Shortest Path First
- IETF
  - Internet Engineering Task Force
- Link state advertisement (LSA)
  - An announcement of updated link state information when routes change
- "Hello" packets
  - Packets used with the OSPF protocol to verify that links are still communicating
- Areas
  - Smaller OSPF networks partitioned from a large OSPF network
- Backbone
  - The primary path for data traffic to and from destinations and sources in a campus network
- Variable-length subnet masks
  - Subnet masks that better fit the needs of a network, thereby minimizing the waste of IP addresses when interconnecting subnets

Advantages and Disadvantages of OSPF
| Advantages | Disadvantages |
| ---------- | ------------- |
| Not proprietary; available for use by all vendors | Can be very complicated to implement |
| Link state changes are immediately reported, which enables rapid convergence | Is process intensive due to routing table calculations |
| Consumes very little network bandwidth | Intermittent routes that are going up and down create excessive LSA updates; this is called route flapping |
| Uses VLSM | Uses areas to partition the network into smaller networks, minimizing the number of route calculations |

- Route flapping
  - Intermittent routes going up and down creating excessive LSA updates
- IS-IS
  - Intermediate System to Intermediate System
- NET
  - In IS-IS
  - The Network Entity Title

**9-7 Configuring the Open Shortest Path First (OSPF) Routing Protocol:**
- router ospf [process id]
  - The command used to enable OSPF routing
- Network number
  - Another name for the IP subnet
- Wildcard bits
  - The inverse mask bits used to match network IP addresses to interface IP addresses
- Area 0
  - In OSPF, the root area, or backbone, for the network

**9-8 Advanced Distance Vector Protocol: Configuring Enhanced Interior Gateway Routing Protocol (EIGRP):**
- EIGRP
  - Enhanced Interior Gateway Routing Protocol

Four Components of EIGRP:
| Component | Description |
| --------- | ----------- |
| Neighbor Discovery/Recovery | Learns about other routers on directly attached networks, can discover whether neighbor routers are unreachable, is accomplished by periodically sending "Hello" packets, which are used to verify a neighbor router is functioning |
| Reliable Transport Protocol | Can guarantee delivery of EIGRP packets to neighbor routers, both unicast and multicast packet transmission are supported |
| DUAL Finite State Machine | EIGRP tracks all routes advertised by its neighbors and performs route computation to obtain loop-free routing |
| Protocol Dependent Modules | Handle network layer, protocol-specific requirements, uses information to make routing decisions |

**9-9 IPv6 Routing:**
- RIPng
  - Routing Information Protocol next generation
- [rip_tag]
  - A tag that is used to identify the RIP process
- OSPFv3
  - Open Shortest Path First version 3