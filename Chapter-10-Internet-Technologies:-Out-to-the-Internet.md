# Chapter 10 - Internet Technologies: Out to the Internet

**10-1 Introduction:**
- Wide area network (WAN)
  - A network that uses the telecommunications network to interconnect sites that are geographically distributed throughout a region, a country, or the world

**10-2 The Line Connection:**
- HSSI
  - High-speed serial interface
- OC
  - Optical carrier
- DS-0 to DS-3; T1 to T3
  - Common telecommunication data rates
- DS
  - Digital signal
- Telco
  - The local telephone company
- Telco cloud
  - The telecommunications carrier's switched network used to transport data to its destination
  - The interconnected networks on the Internet
- Multiplexed
  - Combined data packets for transport
- Point of presence (POP)
  - The point where a customer connects network data traffic to a telecommunications carrier
- Line of demarcation
  - The point where ownership of telecommunications equipment changes from the telecommunications carrier to the user
- CSU/DSU
  - Channel service unit/data service unit
- HDLC
  - High-Level Data Link Control
- PPP
  - Point-to-Point Protocol

**10-3 Remote Access:**
- V.44/V.34
  - The standard for all analog modem connections with a maximum data rate of up to 34Kbps
  - V.44 provides improved data compression, smaller file sizes that provide faster file transfers, and improved web browsing
- V.92/V.90
  - The standard for a combination analog and digital modem connection with a maximum data rate of 56Kbps
  - V.92 provides a quick connect feature that cuts down on negotiation and handshake time compared to V.90
- Asymmetric Operation
  - Modem operation in which the data transfer rates to and from the service provider differ
- Cable modem
  - A modem that can use the high bandwidth of a cable television system to deliver high-speed data to and from the service provider
- DOCSIS
  - Data Over Cable Service Interface Specification
- Ranging
  - A technique that cable modems use to determine the time it takes for data to travel to the cable head end
- xDSL
  - A generic representation of the various DSL technologies that are available
- DSL
  - Digital subscriber line
- ADSL (Asymmetric DSL)
  - A service providing up to 1.544Mbps from the user to the service provider and up to 8Mbps back to the user from the service provider
- Discrete Multitone (DMT)
  - A multicarrier technique used to transport digital data over copper telephone lines
- RAS
  - Remote access server
- Client
  - A computer connected to a network that accesses services from the server
- Peer
  - A computer that uses and provides resources to a network
- Peer-to-Peer Network
  - A network in which all computers in the network provide similar services, including server functions
- Client/Server Network
  - A network in which the server handles multiple requests from multiple clients for multiple services

Advantages and Disadvantages of a Peer-to-Peer Network:
| Advantages | Disadvantages |
| ---------- | ------------- |
| Easy to set up the network | Resource sharing can affect the performance of the computers |
| No centralized network administration | Poor security |
| Low cost | Users must administer their own computer |
| Users control the resource sharing | No central file server |
| ------------- | No centralized administration of the computer's resources |

Advantages and Disadvantages of a Client/Server Network:
| Advantages | Disadvantages |
| ---------- | ------------- |
| Centralized file storage | Client/server software and licenses can be expensive |
| Centralized network security | Server hardware can be expensive |
| easy sharing of the network resources | Requires a network administrator |
| ------------- | Network bandwidth/resource requirements |

**10-4 Metro Ethernet/Carrier Ethernet:**
- Metro Ethernet (Metropolitan Ethernet)
  - An extension of the Ethernet infrastructure beyond the internal network infrastructure
- Carrier Ethernet
  - An extension of the Ethernet infrastructure that covers much more than just a metropolitan area
- Metro Ethernet Forum (MEF)
  - A nonprofit organization that defines Metro-Carrier Ethernet specifications
- User-Network Interface (UNI)
  - The demarcation point between customer equipment and a service provider
- Ethernet Service Definition
  - A framework that defines the Ethernet service types
- Ethernet Virtual Connection (EVC)
  - An association of two or more UNIs
- E-Line Service Type (E-Line)
  - A service type that provides a point-to-point Ethernet virtual connection between two UNIs
- E-LAN Service Type (E-LAN)
  - A service type that provides connectivity to two or more subscriber sites using the same EVC
- E-Tree Service Type (E-Tree)
  - A service type that provides more of a husband-spoke environment or a root-and-leaf environment

**10-5 Network Services: DHCP and DNS:**
- BOOTP
  - Bootstrap protocol
- DHCP
  - Dynamic Host Configuration Protocol
- Lease time
  - The amount of time that a client can hold an IP address
- APIPA
  - Automatic Private IP Addressing
- Unicast
  - A transmission in which a packet has a fixed destination
- MT Discover
  - Message type discover
  - A DHCP Discover packet
- MT Offer
  - Message type offer
  - A DHCP offer packet
- MT Request
  - Message type request
  - A DCHP request packet
- MT ACK
  - Message type acknowledgment
  - A DHCP ACK packet
- SOHO
  - Small office/home office
- NOC
  - Network operations center
- DNS
  - Domain Name Service
- Forward DNS (Forward Zone)
  - Translation of a name to an IP address
- Reverse DNS (Reverse Zone)
  - Translation of an IP address to a name
- TLD
  - Top-level domain
- Country domain
  - Usually two letters, such as .us (United States) or .ca (Canada)
  - Define the location of the domain server for a country
- Root servers
  - A group of servers that exist using well-known IP addresses that have been programmed into DNS servers
- IANA
  - Internet Assigned Numbers Authority
- ICANN
  - Internet Corporation for Assigned Names and Numbers
- Domain Registrar
  - An organization that is authorized to register Internet domain names
- PTR Record (Pointer Record)
  - The reverse of an A record
- CNAME Record (Canonical Name Record)
  - An alias of a hostname
- NS Record (Name Server Record)
  - A record that specifies the name of the authoritative name server of the domain
- TXT Record (Text Record)
  - A record that is used to hold arbitrary text information of the domain
- SPF
  - Sender Policy Framework
- DKIM
  - Domain Keys Identified Mail
- SRV Record (Service Record)
  - A record that is used to identify a host (or hosts) that offers a specific type of service
- AAAA (Quad-A) Record
  - DNS record for IPv6

**10-6 Internet Routing: BGP:**
- Stubby areas
  - Areas that do not accept routes from the Internet
- Totally stubby areas
  - Areas that use only a default route to reach destinations external to the autonomous system
- BGP
  - Border Gateway Protocol
- Multihomed
  - A customer that has more than one Internet connection
- AS
  - Autonomous systems
- ASN
  - Autonomous systems number
- Peering
  - An agreement about the exchange of data traffic between large and small ISPs or between a router and its neighbor router
- iBGP
  - Internal Border Gateway Protocol
- eBGP
  - External Border Gateway Protocol

**10-7 Analyzing Internet Data Traffic:**
- Outbound data traffic
  - Data traffic leaving the network
- Inbound data traffic
  - Data traffic entering the network