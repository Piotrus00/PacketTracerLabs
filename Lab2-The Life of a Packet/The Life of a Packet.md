# DNS Client Configuration and ARP Cache Analysis Lab

## Overview
This lab focused on configuring Cisco routers as DNS clients, verifying hostname resolution using a dedicated DNS server, and analyzing ARP cache behavior within a Packet Tracer network environment.

A Packet Tracer server with IP address `10.10.10.10` was used as the DNS server for hostname resolution of routers R1, R2, and R3.

---

# Tasks Completed

## DNS Client Configuration
- Configured routers R1, R2, and R3 to use the DNS server located at `10.10.10.10`.
- Implemented DNS client functionality using Cisco IOS DNS configuration commands.
- No domain name or domain search list was configured, as hostname-only resolution was required.

---

## Hostname Resolution Verification
### From R1
- Verified successful DNS resolution and connectivity by pinging:
  - `R2`
  - `R3`
- Confirmed that hostname-based communication functioned correctly through the configured DNS server.

### From R3
- Verified successful DNS resolution and connectivity by pinging:
  - `R1`
  - `R2`
- Confirmed bidirectional hostname resolution across the network.

---

## DNS Functionality Validation
- Observed that initial DNS requests required additional response time while hostname resolution was performed.
- Verified that routers successfully translated hostnames into IP addresses before initiating ICMP communication.

---

# ARP Cache Examination

## ARP Behavior Analysis
- Analyzed whether router R1 should contain an ARP entry for R3.
- Determined that R1 does not require a direct ARP entry for R3 because ARP operates only within the local Layer 2 broadcast domain.
- Verified that R1 instead resolves the MAC address of the next-hop device used to reach remote networks.

---

## ARP Cache Verification
### R1
- Displayed the ARP cache table on R1.
- Verified entries for directly connected neighboring devices and interfaces.

### R2
- Examined ARP cache entries on R2.
- Confirmed that MAC-to-IP mappings were dynamically learned through network communication.

### R3
- Verified ARP cache operation on R3.
- Observed entries corresponding to directly reachable devices within the local network segment.

---

## Network Observations
- Confirmed that ARP entries are dynamically created after communication occurs.
- Verified that remote devices do not appear directly in ARP tables unless they exist on the same local broadcast domain.
- Demonstrated the relationship between DNS resolution, IP routing, and ARP-based Layer 2 communication.

---

# Technologies Used
- Cisco Packet Tracer
- Cisco IOS CLI
- DNS Client Configuration
- ARP Cache Verification
- ICMP Connectivity Testing
- Layer 2 and Layer 3 Networking Concepts

---

# Result
The lab successfully demonstrated:
- DNS client configuration on Cisco routers,
- Hostname-based connectivity testing,
- Proper DNS resolution through a dedicated DNS server,
- Dynamic ARP cache learning,
- The distinction between local Layer 2 communication and routed Layer 3 communication.