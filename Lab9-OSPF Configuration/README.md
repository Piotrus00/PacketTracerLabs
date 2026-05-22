# OSPF Configuration, Cost, Multi-Area Design, and DR/BDR Lab

## Overview
This lab focused on configuring and analyzing OSPF in both single-area and multi-area topologies. It covered router ID selection, adjacency formation, cost tuning, equal-cost load balancing, default route injection, route summarization, and Designated Router (DR/BDR) election behavior on broadcast networks.

The topology included routers R1–R9 with multiple OSPF areas and external Internet connectivity via a service provider network.

---

# Single-Area OSPF Configuration

## Loopback Configuration
- Configured Loopback0 on each router:
  - IP format: `192.168.0.x/32` (x = router number)
- Verified loopback interfaces were reachable via OSPF after convergence.

---

## OSPF Process Setup
- Enabled single-area OSPF on routers R1–R5.
- Advertised all internal `10.0.0.0/8` networks.
- Explicitly excluded:
  - `172.16.0.0/24`
  - `203.0.113.0/24` (ISP network)

---

## Router ID Verification
- Expected OSPF Router ID on R1:
  - Highest loopback IP (`192.168.0.1`)
- Verified router ID selection priority:
  1. Manual router-id (if configured)
  2. Highest loopback interface IP
  3. Highest active interface IP

---

## Adjacency Formation
- Verified OSPF neighbor relationships between all routers.
- Confirmed full adjacency establishment in the single-area topology.

---

## Routing Table Verification
- Confirmed OSPF installed:
  - All `10.x.x.x` networks
  - All loopback `/32` networks
- Verified correct SPF-based route selection.

---

# OSPF Cost and Path Selection

## Reference Bandwidth Configuration
- Set reference bandwidth so that:
  - 100 Gbps interface cost = 1

---

## Interface Cost Verification
- Verified FastEthernet interfaces had high OSPF cost due to:
  - Low bandwidth relative to reference bandwidth
- Observed calculated cost behavior based on bandwidth formula.

---

## Path Selection (R1 → 10.1.2.0/24)
- Two possible paths:
  - Via R2
  - Via R5

- Initially:
  - Only one path installed due to equal-cost conditions not being met

---

## Load Balancing Configuration
- Adjusted OSPF cost to create equal-cost paths.
- Verified that R1 installed:
  - ECMP (Equal Cost Multi-Path) routes
- Confirmed traffic load balancing across:
  - R2
  - R5

---

# Default Route Injection

## Internet Route Configuration
- Configured static default route on R4 toward:
  - `203.0.113.2` (Service Provider)

---

## OSPF Default Propagation
- Injected default route into OSPF domain.
- Verified all routers learned:
  - `0.0.0.0/0` via OSPF

---

## Connectivity Verification
- Confirmed all routers had Internet reachability via R4.
- Ensured ISP routes were not advertised back into OSPF domain.

---

# Multi-Area OSPF Configuration

## Area Design
- Converted topology to multi-area OSPF:
  - R3 and R4 → Backbone (Area 0)
  - R1 → Area 1
  - R2 and R5 → Area Border Routers (ABRs)

---

## Convergence and Interface Verification
- Verified correct area assignments per interface.
- Confirmed OSPF adjacencies reformed after topology changes.

---

## Routing Table Impact
- Observed R1 routing table changes:
  - Reduced number of detailed inter-area routes
  - Introduction of inter-area summary routes

- Confirmed slower convergence initially, then stabilization.

---

## Route Reduction Analysis
- Fewer routes observed on R1 due to:
  - Inter-area summarization
  - Hierarchical OSPF design reducing LSDB scope

---

## Route Summarization (ABRs)
- Configured summary routes on ABRs:
  - `10.0.0.0/16`
  - `10.1.0.0/16`

---

## Verification of Summaries
- Confirmed R1 received:
  - Single summary route for `10.1.0.0/16`
- Verified summaries originated from:
  - Both R2 and R5

---

## Load Balancing Observation
- Despite dual ABRs advertising summaries:
  - R1 used only one path (R2)

### Reason:
- OSPF selects a single best path unless:
  - Equal cost exists
- Summary routes had different metrics or next-hop costs

---

# DR/BDR Election (Broadcast Networks)

## Loopback and OSPF Activation (R6–R9)
- Configured Loopback0 on R6–R9:
  - `192.168.0.6/32` to `192.168.0.9/32`
- Enabled OSPF on:
  - Loopback0
  - FastEthernet0/0
- Assigned to Area 0

---

## Reference Bandwidth Adjustment
- Set reference bandwidth so:
  - 100 Gbps = cost 1

---

## DR/BDR Election Verification
- Expected behavior:
  - Router with highest OSPF priority or Router ID becomes DR
  - Second highest becomes BDR

- Verified election results using OSPF neighbor state:
  - DR selected based on interface priority and Router ID

---

## Manual DR Assignment
- Configured R6 as Designated Router (DR) without IP changes.
- Achieved by adjusting OSPF interface priority.

---

## Verification
- Confirmed:
  - R6 = DR
  - One router = BDR
  - Remaining routers = DROTHER
- Verified via OSPF neighbor table and interface state.

---

# Technologies Used
- Cisco Packet Tracer
- OSPF Single-Area Configuration
- OSPF Multi-Area Design
- Loopback Interfaces
- OSPF Cost Calculation
- Reference Bandwidth Tuning
- Equal-Cost Multi-Path (ECMP)
- Route Summarization
- Default Route Injection
- DR/BDR Election (Broadcast Networks)

---

# Result
The lab successfully demonstrated:
- OSPF single-area and multi-area design principles,
- Router ID selection behavior,
- Cost-based path selection and load balancing,
- Hierarchical routing with ABRs and summarization,
- Default route propagation into OSPF,
- DR/BDR election mechanics on broadcast segments,
- Control of traffic flow using OSPF metrics and interface priorities.