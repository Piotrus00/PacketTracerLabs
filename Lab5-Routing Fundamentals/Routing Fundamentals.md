# Connected, Static, Summary Routes and Path Selection Lab

## Overview
This lab focused on Cisco IOS routing behavior including connected and local routes, static routing, summary routing, longest prefix match, and default routing with load balancing. The topology included multiple routers (R1–R5) and end devices (PC1–PC3).

The objective was to understand how routing tables are built automatically, how manual routing influences path selection, and how traffic flows are determined in multi-path environments.

---

# Tasks Completed

## Initial Router Configuration
- Declined the initial configuration dialog on all routers.
- Configured hostnames on all routers according to the lab topology.
- Assigned IP addresses to R1 based on the provided topology diagram.

---

## Connected and Local Routes Verification
- Verified that R1 automatically installed:
  - Connected routes (`C`)
  - Local routes (`L`) (supported in IOS 15 and later)

- Confirmed that:
  - Not all directly connected networks had separate visible entries in older routing behavior contexts.
  - Local host routes existed for each interface IP address.

---

## Connectivity Testing (PC Layer)
- Verified end-to-end connectivity:
  - PC1 successfully pinged PC2.
- Verified that PC1 could not reach PC3 initially due to incomplete routing configuration.

---

## Path Verification (Traceroute)
- Used `tracert` from PC1 to PC2.
- Confirmed the traffic path followed the expected next-hop router sequence defined by the topology.
- Verified routing decisions based on hop-by-hop forwarding behavior.

---

## Static Routing Configuration

### Router IP Configuration
- Configured IP addresses on R2, R3, and R4 according to topology requirements.
- Left R4 Internet interface FastEthernet 1/1 unconfigured initially.
- R5 was not configured at this stage.

---

### Connectivity Verification
- Verified PC3 connectivity to its default gateway `10.1.2.1`.
- Confirmed basic Layer 3 reachability before static routing implementation.

---

### Static Route Deployment
- Configured static routes on:
  - R1
  - R2
  - R3
  - R4

- Enabled full connectivity between all subnets using explicit `/24` routes.
- Verified successful communication between:
  - PC1
  - PC2
  - PC3

---

### Path Analysis
- Verified traffic flow from PC1 to PC3 using `tracert`.
- Confirmed routing followed statically defined next-hop paths across the topology.

---

## Summary Routing

### Static Route Removal and Restoration
- Removed all static routes on R1.
- Verified loss of connectivity between PC1 and PC3.
- Restored connectivity using a single summary route on R1.

### Summary Route Verification
- Confirmed that:
  - Individual `/24` static routes were no longer present for remote networks.
  - A summarized route replaced multiple specific routes.
- Verified restored connectivity between PC1 and PC3.

---

## Longest Prefix Match and Path Optimization

### R5 Configuration
- Configured IP addressing on R5 according to topology.
- No additional routes were initially configured.

### Routing Behavior Verification
- Verified reachability from PC1 to R5 FastEthernet 0/0 interface.
- Observed path selection based on existing routing information and longest prefix match rules.

### Path Optimization
- Applied a single routing command to R1 to ensure shortest-path routing to directly connected networks.
- Verified updated routing behavior prioritizing optimal next-hop selection.

### Traffic Path Verification
- Confirmed forward path:
  - PC1 → R1 → intermediate routers → R5
- Confirmed return path symmetry after optimization.

---

## Default Route and Load Balancing

### Internet Gateway Configuration
- Configured IP addressing on R4 FastEthernet 1/1 (Internet-facing interface).
- Implemented default routing for all PCs via R4.

### Default Route Implementation
- Ensured all PCs had a default route pointing toward R4 as the Internet gateway.

### Load Balancing Configuration
- Configured routing such that traffic from PC1 and PC2 toward the Internet was distributed across:
  - R2
  - R5

- Verified equal-cost path behavior and load sharing where applicable.

---

# Technologies Used
- Cisco Packet Tracer
- Cisco IOS CLI
- Static Routing
- Summary Routing
- Connected and Local Routes (C/L)
- Longest Prefix Match
- Default Routing
- Load Balancing
- Traceroute (ICMP TTL analysis)

---

# Result
The lab successfully demonstrated:
- Automatic installation of connected and local routes,
- Static route configuration across multi-router topologies,
- Route summarization and its effect on routing tables,
- Longest prefix match behavior in path selection,
- Default route usage for external connectivity,
- Load balancing across multiple equal-cost paths,
- End-to-end verification of routing decisions using connectivity tests and traceroute analysis.