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
| KX | Key eXchanger record | Used with some cryptographic systems (not including DNSSEC) to identify a key management agent for the associated domain-name. Note that this has nothing to do with DNS Security. It is informational status, rather than being on the IETF standards-track. It has always had limited deployment, but is still in use. |
| LOC | Location record | Specifies a geographical location associated with a domain name |
| MX | Mail exchange record | Maps a domain name to a list of message transfer agents for that domain |
| NAPTR | Naming Authority Pointer | Allows regular expression based rewriting of domain names which can then be used as URLs, further domain names to lookups, etc. |
| NS | Name server record | Delegates a DNS zone to use the given authoritative name servers |
| NSEC | Next-Secure record | Part of DNSSEC -- used to prove a name does not exist. Uses the same format as the (obsolete) NXT record. |
| NSEC3 | NSEC record version 3 | An extension to DNSSEC that allows proof of nonexistence for a name without permitting zonewalking |
| NSEC3PARAM | NSEC3 parameters | Parameter record for use with hSEC3 |
| PTR | Pointer record | Pointer to a canonical name. Unlike a CNAME, DNS processing does NOT proceed, just the name is returned. The most common use is for implementing reverse DNS lookups, but other uses include such things as DNS-SD. |
| RRSIG | DNSSEC signature | Signature for a DNSSEC -- secured record set. Uses the same format as the SIG record. |
| RP | Responsible person | Information about the responsible person(s) for the domain. Usually an email address with the @ replaced by a. |
| SIG | Signature | Signature record used in SIG(0) (RFC 2931) and TKEY (RFC 2930) RFC 3755 designated RRSIG as the replacement for SIG for use within DNSSEC. |
| SOA | Start of a [a zone of] authority record | Specifies authoritative information about a DNS zone, including the primary name server, the email of the domain administrator, the domain serial number, and several times relating to refreshing the zone. |
| SPF | Sender Policy Framework | Specified as part of the SPF protocol as an alternative to storing SPF data in TXT records, using the same format. It was later found that the majority of SPF deployments lack proper support for this record type, and support for it was discontinued. |
| SRV | Service locator | Generalized service location record, used for newer protocols instead of creating protocol-specific records such as MX. |
| SSHFP | SSH Public Key Fingerprint | Resource record for publishing SSH public host fingerprints in the DNS System, in order to aid in verifying the authenticity of the host. RFC 6594 defines ECC SSH keys and SHA-256 hashes. |
| TA | DNSSEC Trust Authorities | Part of a deployment proposal for DNSSEC without a signed DNS root. Uses the same format as the DS record. | 
| TKEY | Secret key record | A method of providing keying material to be used with TSIG that is encrypted under the public key in an accompanying KEY RR. |
| TLSA | TSLA certificate association | A record for DNS-based Authentication of Named Entities (DANE). RFC 6698 defines "The TLSA DNS resource record is used to associate a TLS server certificate or public key with the domain name where the record is found, thus forming a 'TSLA certificate association'". |
| TSIG | Transaction Signature | Can be used to authenticate dynamic updates as coming from an approved client, or to authenticate responses as coming from an approved recursive name server similar to DNSSEC. |
| TXT | Text record | Originally for arbitrary human-readable text in a DNS record. Since the early 1990s, however, this record more often carries machine-readable data, such as specified by RFC 1464, opportunistic encryption, Sender Policy Framework, DKIM, DMARC, DNS-SD, etc. |

| **Code** | **Description** | **Function** |
| -------- | --------------- | ------------ |
| * | All cached records | Returns all records of all types known to the name server. If the name server does not have any information on the name, the request will be forwarded on. The records returned may not be complete. For example, if there is both an A and MX for a name, but the name server has only the A record cached, only the A record will be returned. Sometimes referred to as "ANY", for example in Windows nslookup and Wireshark. |
| AXFR | Authoritative Zone Transfer | Transfer entire zone file from the master name server to secondary name servers. |
| IXFR | Incremental Zone Transfer | Request a zone transfer of the given some but only differences from a previous serial number. This request may be ignored and a full (AXFR) sent in response if the authoritative server is unable to fulfill the request due to configuration or lack of required deltas. | 
| OPT | Option | This is a "pseudo DNS record type" needed to support EDNS |