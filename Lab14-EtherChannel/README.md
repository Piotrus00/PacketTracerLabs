# LACP, PAgP, Static and Layer 3 EtherChannel Lab

## Overview
This lab focused on EtherChannel implementation using LACP, PAgP, and static bundling across access and distribution layers, followed by Layer 3 EtherChannel configuration between multilayer switches. The exercise also included bandwidth analysis, redundancy verification, and OSPF integration over EtherChannel links.

---

# Initial Bandwidth Analysis

## Access Layer Connectivity
- Access switches Acc3 and Acc4 each had two FastEthernet uplinks.
- Initial total inter-switch bandwidth was limited to:
  - 2 × FastEthernet links per uplink path
- Effective bandwidth was dependent on STP forwarding state (no aggregation initially).

---

# LACP EtherChannel Configuration (Acc3)

## Configuration
- Converted uplinks between Acc3 and CD1/CD2 to **LACP EtherChannel**.
- Configured interfaces into a single logical Port-Channel.
- Added interface descriptions on Port-Channel interfaces for clarity and operational safety.

---

## Verification
- Confirmed EtherChannel status:
  - Bundled interfaces active
  - LACP negotiation successful
- Verified load balancing across member links.

---

# PAgP EtherChannel Configuration (Acc4)

## Configuration
- Converted uplinks between Acc4 and CD1/CD2 to **PAgP EtherChannel**.
- Enabled PAgP negotiation on participating interfaces.

---

## Verification
- Confirmed successful EtherChannel formation.
- Verified stable port-channel operation between switches.

---

# Static EtherChannel Configuration (CD1 ↔ CD2)

## Configuration
- Configured static EtherChannel (on mode) between CD1 and CD2.
- No negotiation protocol used.

---

## Verification
- Confirmed EtherChannel formed successfully.
- Verified all member links were bundled correctly.

---

## Updated Bandwidth Analysis
- After EtherChannel deployment:
  - Aggregated links provided combined bandwidth across multiple physical interfaces
  - Effective throughput increased proportionally to number of active links
- Traffic distribution achieved via load-balancing mechanisms.

---

# Layer 3 EtherChannel Configuration

## Switch-to-Switch L3 Links

### Switch1 ↔ Switch2
- Configured LACP Layer 3 EtherChannel on:
  - Gi1/0/1
  - Gi1/0/2
- Assigned IPs:
  - Switch1: `192.168.0.1/30`
  - Switch2: `192.168.0.2/30`

---

### Switch1 ↔ Switch3
- Configured LACP Layer 3 EtherChannel on:
  - Gi1/0/3
  - Gi1/0/4
- Assigned IPs:
  - Switch1: `192.168.0.5/30`
  - Switch3: `192.168.0.6/30`

---

### Switch2 ↔ Switch3
- Configured LACP Layer 3 EtherChannel on:
  - Gi1/0/5
  - Gi1/0/6
- Assigned IPs:
  - Switch2: `192.168.0.9/30`
  - Switch3: `192.168.0.10/30`

---

## Verification
- Confirmed all Layer 3 EtherChannels:
  - Came up successfully
  - Operated as routed interfaces
- Verified IP connectivity between switches.

---

# OSPF Configuration over EtherChannel

## OSPF Deployment
- Enabled OSPF Area 0 on all Layer 3 EtherChannel interfaces.
- Advertised all `/30` subnets.

---

## Adjacency Verification
- Verified OSPF neighbor relationships formed between:
  - Switch1 ↔ Switch2
  - Switch1 ↔ Switch3
  - Switch2 ↔ Switch3

- Confirmed adjacency after convergence delay.

---

## Routing Table Verification
- Verified each switch had routes to:
  - All directly connected /30 EtherChannel networks
  - Remote switch networks via OSPF

---

# Spanning Tree Interaction

## Expected STP Behavior
- EtherChannel links treated as single logical links by STP.
- No intra-bundle blocking occurs.

---

## STP Blocking Verification
- Identified that STP does not block individual member ports within EtherChannel bundles.
- Any blocking behavior occurs only on non-bundled redundant paths if present.

---

# Technologies Used
- Cisco Packet Tracer
- LACP (IEEE 802.3ad)
- PAgP (Cisco Proprietary)
- Static EtherChannel
- Layer 3 EtherChannel (Routed Port-Channels)
- OSPF Area 0
- Load Balancing Across Bundles
- Spanning Tree Interaction with EtherChannel

---

# Result
The lab successfully demonstrated:
- Aggregation of multiple physical links into logical EtherChannels,
- Comparison between LACP, PAgP, and static bundling,
- Increased bandwidth and redundancy through link aggregation,
- Layer 3 EtherChannel routing between switches,
- OSPF adjacency formation over aggregated links,
- Integration of EtherChannel with STP and routing protocols,
- Verification of loop-free and resilient multi-switch topology.