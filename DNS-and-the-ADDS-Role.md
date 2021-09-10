# Lab 02 - DNS and the ADDS Role

**Summary:** Any sizeable environment needs a Domain Name Server (DNS) so that you don't need to manually associate IP addresses with hostnames. In Windows environments, you will often find that the DNS Server and a directory lookup service called active directory are combined on one platform. We will configure such a system on a Windows Server 2019 virtual machine that provides domain name and active directory services for the 10.0.5.0/24 network.

**Reflection:** Before starting this lab, I thought that this lab was gonna take me a while because the instructions doc is 23 pages long. The lab took some time and I had a bit of trouble with some of the instructions but I eventually finished it with everything working, which is great or else I messed up somewhere and that would take a lot of time to figure out how to fix it. Creating a DNS server wasn't as hard as I thought it was and I learned that I learned that I need to read the instructions more carefully, especially when the solution to the error is on the next page.

## **Notes from today:**

### Microsoft Active Directory
- Super powerful
- One of the top 3 places for attackers to attack
  - Accessibility

### AD - Core Services
- Active Directory Services
- DNS (if DNA is not available, Microsoft will install it during the AD Setup Wizard)
- DHCP
  - Dynamic Host Control Protocol

### DNS
- DNS is everywhere
- Has zones and records

### DNS Record Types
- A --> Address Records used to resolve a name to an IPv4 address
  - The most common record
  - Forward Lookup Zone
- CNAME --> Canonical Name Record used to alias one name to another
  - Alias
- AAAA --> Address Record to used to resolve IPv4 address to a name
- PTR --> Pointer Record used to resolve IPv4 address to a name
  - Inverse query
  - Reverse Lookup Zone
- MX --> Mail Exchange used to identify the email servers for a domain
- SRV --> Server locator used to locate services such as SIP servers, Conference Servers or other services