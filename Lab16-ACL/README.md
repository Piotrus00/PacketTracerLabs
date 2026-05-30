# README – Access Control Lists (ACL) Lab

## Overview

This lab focused on implementing and testing different types of Access Control Lists (ACLs) on Cisco routers to control network access while maintaining required connectivity between hosts.

The exercise included Standard ACLs, Extended ACLs, and Named ACLs.

## Tasks Completed

### Standard ACL

* Configured a Standard ACL on R1.
* Applied the ACL in the outbound direction.
* Prevented hosts from pinging R2 while allowing other network traffic to continue operating normally.
* Verified the filtering behavior using ICMP connectivity tests.

### Extended ACL 1

* Configured an Extended ACL on R1 in the outbound direction.
* Blocked both Telnet and ICMP access to R2 from all networks except **10.0.1.0/24**.
* Allowed hosts in **10.0.1.0/24** to establish Telnet sessions with R2.
* Maintained normal communication between hosts in other networks, including host-to-host ping traffic.
* Verified access restrictions and permitted connections.

### Extended ACL 2

* Implemented the same security policy as Extended ACL 1 using a different ACL design approach.
* Achieved identical results through alternative rule placement and filtering logic.
* Verified that Telnet and ICMP restrictions towards R2 remained effective while preserving other network connectivity.

### Named ACL

* Created a named ACL with more granular access control.
* Allowed Telnet access to R2 only from PC1.
* Denied Telnet access to R2 for all other PCs.
* Allowed ICMP (ping) access to R2 only from PC2.
* Denied ICMP access to R2 for all other PCs.
* Ensured all other traffic and network connectivity remained operational.
* Verified the ACL behavior through Telnet and ping testing from multiple hosts.

## Verification

The following tests were performed:

* ICMP connectivity testing (ping).
* Telnet access testing.
* ACL hit verification.
* Confirmation that permitted traffic was unaffected.
* Validation that denied traffic matched the required security policy.

## Conclusion

The lab demonstrated the use of Standard, Extended, and Named ACLs to enforce different levels of network access control. Various ACL design methods were used to achieve specific security requirements while maintaining necessary connectivity between network devices and users.
