# DNS Connectivity Troubleshooting Lab

## Overview
This lab focused on troubleshooting DNS connectivity issues within a Cisco Packet Tracer network environment. A Packet Tracer server configured with IP address `10.10.10.10` was intended to provide DNS resolution services for routers R1, R2, and R3.

The objective of the exercise was to identify and resolve issues preventing routers from successfully communicating with the DNS server and resolving hostnames.

---

# Tasks Completed

## Initial Problem Verification
- Investigated reports indicating that DNS services were not functioning correctly.
- Verified the issue from router R3 by attempting a Telnet connection to the DNS server at `10.10.10.10`.
- Observed that the connection attempt timed out, confirming that communication with the DNS server was failing.

---

## DNS Service Troubleshooting
- Performed systematic troubleshooting to determine the source of the connectivity problem.
- Checked Layer 3 connectivity between routers and the DNS server.
- Verified interface configurations and operational status.
- Examined routing information to ensure the DNS server network was reachable.
- Investigated possible misconfigurations affecting communication with the DNS server.

---

## DNS Server Verification
- Accessed the Packet Tracer server configuration through the `Services` tab.
- Verified DNS service configuration and hostname records.
- Confirmed that hostname entries for:
  - `R1`
  - `R2`
  - `R3`
  were correctly configured on the DNS server.

---

## Problem Resolution
- Corrected all identified network and DNS configuration issues.
- Restored successful communication between router R3 and the DNS server.
- Verified that DNS queries were successfully processed after troubleshooting.

---

## Hostname Resolution Validation
- Confirmed successful DNS functionality by pinging router R1 from R3 using the hostname:
  - `ping R1`
- Verified that hostname resolution correctly translated the hostname into its associated IP address.
- Confirmed end-to-end connectivity after repairs were completed.

---

# Troubleshooting Areas Covered
- DNS server accessibility
- Interface status verification
- IP addressing validation
- Routing verification
- DNS record validation
- Connectivity testing using Telnet and ICMP
- End-to-end hostname resolution testing

---

# Technologies Used
- Cisco Packet Tracer
- Cisco IOS CLI
- DNS Services
- Telnet Connectivity Testing
- ICMP Testing
- Routing Troubleshooting
- Network Diagnostics

---

# Result
The lab successfully demonstrated:
- DNS troubleshooting methodologies,
- Verification of DNS server accessibility,
- Network connectivity diagnostics,
- DNS service validation,
- Resolution of routing and configuration issues,
- Successful hostname-based communication within the network.