# Lab 4 - DHCP

**Summary:** Have you ever had to manually configure an IP address when connecting to a Wi-Fi or cellular network? Of course not! Behind the scenes, DHCP has been taking care of you. This lab will illustrate how DHCP works and why it is a core service in any network with clients.

**Reflection:** It was fine at the beginning but started running into frustration when starting the DHCP services because I typed 1 instead of l. I also had a lot of anger towards the changing the DHCP server lease time and had a few breakdowns over this. Overall, this wasn't a bad lab but was super frustrating when I got stuck.

**Notes from today:**

Life Without DHCP
- Manual assignment of IP address for all hosts, not just servers
- Some hosts don’t need a static/permanent address (workstations)
- Accounting and IP reconciliation (big spreadsheet)
- Inability to auto configure new hosts
- Layer 2 and 3 troubleshooting in the event of IP conflicts
- Once you get beyond a few hosts, manual addressing schemes become too complex

How it works (DORA)

DORA
D --> Discovery
O --> Offer
R --> Request
A --> Acknowledge (Ack)

67/UDP → destination port of server
68/UDP → destination port of client

![](https://www.computernetworkingnotes.org/images/cisco/ccna-study-guide/csg68-01-how-dhcp-works.png)

Other keywords
- Scope
  - Range of IPs a DHCP server can lease out
- Lease
  - Temp assignment of IP for DHCP client, managed by DHCP server
  - T1 = 50% of lease; T2 = 87.5% of lease
- BOOTP
  - Older protocol which DHCP replaces with extra features
    - Leases
    - Network settings/options

### [Helpful Link](https://www.brennan.id.au/10-DHCP_Server.html)

### [Linux vi commands (also super helpful)](https://www.computerhope.com/unix/uvi.htm)