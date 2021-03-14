# Chapter 2 - Physical Layer Cabling: Twisted Pair

**2-1 Introduction:**

- Physical layer
  - Describes the media interconnecting networking devices
- UTP coupler
  - Used to connect two UTP cables
  - Can be used to couple CAT5 and RJ-11 phone lines but can introduce signal degradation
  - Also called an inline coupler
- BNC connectors
  - Stands for Bayonet Neill-Concelman
  - This type of connector is a quick connect connector for coaxial cable that was commonly used with Thinnet Ethernet cabling
- Fiber coupler
  - Come in a variety of styles that support single-mode and multimode fibers
  - Allow a single fiber to be split into two outputs
  - Multiple input fibers can be combined into one output fiber
- APC and UPC
  - APC stands for angled physical contact
  - UPC stands for ultra physical contact
  - The difference between the two types of connectors is the fiber endface
  - APC has a polished endface at an 8-degree angle
  - UPC endfaces are polished and have no angle
  - Both connectors are easily identified by their color: APC = green and UPC = blue
- Fiber-to-coaxial connector
  - Used to convert an optical signal carried over fiber to an electrical signal carried over coaxial cable
  - A typical application for this is coupling cabling that carries digital optical signal to a digital coaxial cable

**2-2 Structured Cabling:**

- EIA
  - Stands for Electronic Industries Alliance
- TIA
  - Stands for Telecommunications Industry Association
- Campus network
  - Interconnected LANs within a limited geographical area
- EIA/TIA 568-B
  - The standard that defines the six subsystems of a structured cabling system
- Building entrance
  - The point where the external cabling and wireless services interconnect with the internal building cabling
- Entrance Facilites (EF)
  - Another name for building entrance
-  Equipment room (ER)
  - A room set aside for complex electronic equipment such as the network servers and telephone equipment
- Telecommunications closet
  - The location of the cabling termination points that includes the mechanical terminations and the distribution frames
- Telecommunications room (TR)
  - Another name for the telecommunications closet
- Backbone cabling
  - Cabling that interconnects telecommunications closets in the same building and between buildings
- Horizontal cabling
  - Cabling that extends out from the telecommunications closet into the LAN work area
- TCO
  - Stands for telecommunications outlet
- Work area
  - The location of the computers and printers, patch cables, jacks, computer adapter cables, and fiber jumpers
- Main cross-connect (MC)
  - An area that usually connects two or more buildings and is typically the central telecommunications connection point for a campus or building
  - Also called the main distribution frame (MDF) or main equipment room or campus distributor (CD)
- Intermediate cross-connect (IC)
  - The building's connection point to the campus backbone
    - Which links the MC to the horizontal cross-connect (HC)
  - Also called the building distributor (BD)
- Cross-connect
  - A space where you are going to take one or multiple cables and connect them to one or more cables or equipment
- Horizontal cross-connect (HC)
  - The connection between the building distributors and the horizontal cabling to the work area or workstation outlet
  - Also called the floor distributors (FDs)
- Work area outlet (WO)
  - The workstation used to connect devices to the cable plant, typically with CAT3, CAT5, CAT5e, CAT6, CAT6a, and various coaxial cables
    - For example: PCs, printers, servers, phones, televisions, wireless access points
  - Also called the telecommunications outlet (TO)
- 8p8c
  - The proper term for the RJ-45 modular plug
- Patch cable
  - Used to make the physical connection from the computer to the wall plate

**2-3 Unshielded Twisted-Pair Cable:**

- UTP
  - Unshielded twisted pair
- Balanced mode
  - A situation in which neither wire in the wire pairs connects to ground
- Fast ethernet
  - An ethernet system operating at 100Mbps
- Network congestion
  - A slowdown on network data traffic movement
- Bottlenecking
  - Another term for network congestion
- Gigabit ethernet
  - 1000Mbps ethernet
- Full-duplex
  - Refers to the capability to transmit and receive at the same time
- CAT7/7a and CAT6a
  - UTP cable standards that support 10Gbps data rates for a length of 100 meters
- 10GBASE-T
  - 10Gbps over twisted-pair copper
- STP
  - Shielded twisted-pair
- EMI
  - Electromagnetic interference

**2-4 Terminating CAT6/5E/5 UTP Cables:**

- T568A
  - Wire color guidelines specified in the EIA/TIA 568-A standard
- T568B
  - Wire color guidelines specified in the EIA/TIA 568-B standard
- Color map
  - The specification of which wire color connects to each pin on a connector

| Pin Number | 568A Wire Color | 568B Wire Color |
| ---------- | --------------- | --------------- |
| 1 | White-green | White-orange |
| 2 | Green | Orange |
| 3 | White-orange | White-green |
| 4 | Blue | Blue |
| 5 | White-blue | White-blue |
| 6 | Orange | Green | 
| 7 | White-brown | White-brown |
| 8 | Brown | Brown |

- TX
  - Abbreviation for transmit
- RX
  - Abbreviation for receive
- Straight-through cable
  - A cable in which the wire pairs in the cable connect to the same pin numbers on each end
- Wiremap
  - A graphical or text description of the wire connections from pin to pin
- Crossover cable
  - A cable in which the transmit and receive wire pairs are crossed

**2-5 Cable Testing and Certification:**

- Link
  - The point from one cable termination to another
- Full channel
  - All the link elements from the wall plate to the hub or switch
- Attenuation
  - The amount of loss in the signal strength as it propagates down a wire or fiber strand
  - Also called insertion loss
- Near-end crosstalk (NEXT)
  - A measure of the level of crosstalk or signal coupling within a cable, with a high NEXT (dB) value being desirable
- Crosstalk
  - Signal coupling in a cable

**2-6 Gigabit Ethernet Over Copper:**

- 10GBASE-T
  - 10Gbps over twisted-pair copper cable
- IEEE 802.3an-2006 10GBASE-T
  - The standard for 10Gbps
- Alien crosstalk (AXT)
  - Unwanted signal coupling from one permanent link to another
- PSANEXT
  - Power sum alien near-end crosstalk
- PSAACRF
  - Power sum alien attenuation to crosstalk ratio
- F/UTP
  - Foil over twisted-pair cabling
- TCL
  - Transverse conversion loss
- ELTCTL
  - Equal level transverse conversion transfer loss
- LCL
  - Longitudinal conversion loss
- TCTL
  - Transverse conversion transfer loss
- Multilevel encoding
  - A technique used to reduce the bandwidth required to transport data
- Hybrid echo cancellation circuit
  - A circuit that removes the transmitted signal from the receive signal