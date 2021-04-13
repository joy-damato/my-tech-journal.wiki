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
- 