# Lab 8.1 - NAT in Packet Tracer

**Summary:** We configured simple NAT (PAT) to access an Internet Web Server using a simplified model of the Skiff and Foster 202 Labs on Cisco Packet Tracer.

**Useful Commands:**

config t --> used in CLI tab, use after enable to get to Router#, use this command to get to Router (config)#

ip nat pool (name) (ip address) (same ip address) netmask (subnet mask) --> use to create an address pool

access-list (name) permit (broadcast ip) (wildcard subnet mask) --> use to create an access-list

ip nat inside source list (name of access-list) pool (name of address pool) overload --> use to assign the pool and access rule to interfaces with a NAT statement