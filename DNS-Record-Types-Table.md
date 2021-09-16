# DNS Record Types Table

[Source](https://danielmiessler.com/study/dns/#records)

| **Type** | **Description** | **Function** |
| -------- | --------------- | ------------ |
| A | Address record | Returns a 32-bit IPv4 address, most commonly used to map hostnames to an IP address of the host, but also used for DNSBLs, storing subnet masks in RFC 1101, etc. |
| AAAA | IPv6 address record | Returns a 128-bit IPv6 address, most commonly used to map hostnames to an IP address of the host. |
| AFSDB | AFS database | Location of database servers of an AFS cell. This record is commonly used by AFS clients to contact AFS cells outside their local domain. A subtype of this record is used by the obsolete DCE/DFS file system. |
| APL | Address Prefix List | Specify lists of address ranges, e.g. in CIDR format, for various address families. Experimental. |
| CAA | Certification Authority Authorization | CA pinning, constraining acceptable CAs for a host/domain |
| CERT | Certificate record | Stores PKIX, SPKI, PGP, etc. |
| CNAME | Canonical name record | Alias of one name to another: the DNS lookup will continue by retrying the lookup with the new name. |
| DHCID | DHCP identifier | Used in conjunction with the FQDN option to DHCP |
| DLV | DNSSEC Lookaside Validation record | For publishing DNSSEC trust anchors outside of the DNS delegation chain. Uses the same format as the DS record. RFC 5074 describes a way of using these records. |
| DNAME | Delegation Name | DNAME creates an alias for a name and all its subnames, unlike CNAME, which aliases only the exact name in its label. Like the CNAME record, the DNS lookup will continue by retrying the lookup with the new name. |
| DNSKEY | DNS Key record | The key record used in DNSSEC. Uses the same format as the KEY record. |
| DS | Delegation signer | The record used to identify the DNSSEC signing key of a delegated zone |
| IPSECKEY | IPsec Key | Key record that can be used with IPsec |
| KEY | Key record | Used only for SIG(0) (RFC 2931) and TKEY (RFC 2930). RFC 3445 eliminated their use for application keys and limited their use to DNSSEC. RFC 3755 designates DNSKEY as the replacement with DNSSEC. RFC 4025 designates IPSECKEY as the replacement for use with IPsec. |
|