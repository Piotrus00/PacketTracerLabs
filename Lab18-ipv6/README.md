# README – IPv6 Addressing and Routing Lab

## Overview

This lab focused on introducing IPv6 into an existing IPv4 network and creating a dual-stack environment. The existing IPv4 connectivity and routing were already operational, and IPv6 support was added without affecting the IPv4 configuration.

Two Packet Tracer projects were completed:

1. IPv6 Addressing and Static Routing
2. IPv6 Dynamic Routing using OSPFv3

## Tasks Completed

### IPv6 Addressing

* Verified existing IPv4 addressing and connectivity.
* Configured IPv6 global unicast addresses on all routers.
* Configured IPv6 EUI-64 addresses on end hosts.
* Verified automatically generated IPv6 link-local addresses.
* Configured manual link-local addresses on router interfaces.
* Verified IPv6 neighbor discovery and address assignments.

### IPv6 Static Routing

* Configured IPv6 default gateways on end hosts.
* Added IPv6 static routes between networks.
* Verified IPv6 routing tables and connectivity.
* Tested communication between routers and end devices using IPv6.
* Achieved full end-to-end IPv6 connectivity across all networks.

### IPv6 OSPFv3 Routing

A second Packet Tracer file was used to replace static routing with dynamic IPv6 routing.

* Enabled IPv6 routing on all routers.
* Configured OSPFv3 on router interfaces.
* Established OSPFv3 neighbor adjacencies.
* Verified automatic route exchange between routers.
* Tested end-to-end IPv6 connectivity using dynamically learned routes.

## Verification

The following verification tasks were performed:

* IPv4 and IPv6 connectivity testing using ping.
* Validation of IPv6 addressing and link-local addresses.
* Inspection of neighbor tables and routing tables.
* Verification of static and dynamic IPv6 routes.
* End-to-end communication tests between PC1 and PC2.

## Conclusion

The lab demonstrated the deployment of IPv6 in a dual-stack network environment. IPv6 addressing, neighbor discovery, and static routing were successfully configured and tested. In the second part of the exercise, OSPFv3 was implemented to provide dynamic IPv6 routing and automatic route propagation throughout the network.
