# README – NAT Configuration Lab

## Overview

This lab focused on configuring and verifying three types of Network Address Translation (NAT) on router R1:

* Static NAT
* Dynamic NAT
* Port Address Translation (PAT)

The objective was to provide connectivity between internal hosts and external networks while managing the available public IP address space.

## Tasks Completed

### Static NAT

A permanent NAT mapping was created to publish the internal web server (Int-S1) to the Internet using the public IP address **203.0.113.3**. Connectivity was verified by accessing the web server from an external host and checking the NAT translation table.

### Dynamic NAT

A pool of public IP addresses (**203.0.113.4 – 203.0.113.12**) was configured for hosts in the **10.0.2.0/24** network. Addresses were assigned dynamically on a first-come, first-served basis. NAT translations and debug output were used to verify successful address allocation.

### PAT (NAT Overload)

The Dynamic NAT configuration was removed and replaced with PAT. The router’s external interface was reconfigured to obtain its public IP address via DHCP from the service provider. Multiple internal hosts were then able to share the same public IP address using unique source port numbers. Web connectivity to external servers was successfully verified.

## Verification

The following checks were performed throughout the lab:

* Connectivity testing using ping and web browser access.
* Verification of active NAT translations.
* Monitoring NAT operations using debug messages.
* Reviewing NAT statistics to confirm successful translations.

## Conclusion

The lab demonstrated how Static NAT, Dynamic NAT, and PAT are used to provide external connectivity for internal networks. PAT proved to be the most efficient solution, allowing multiple devices to share a single public IPv4 address while maintaining full Internet access.
