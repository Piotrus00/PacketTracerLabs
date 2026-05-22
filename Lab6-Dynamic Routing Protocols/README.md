# Routing Protocols: RIP, OSPF, and EIGRP Lab

## Overview
This lab focused on the configuration, comparison, and troubleshooting of dynamic routing protocols including RIP (RIPv1/RIPv2), OSPF, and EIGRP within a multi-router Cisco Packet Tracer topology.

The exercise explored protocol behavior, routing table changes, metrics, administrative distance, convergence, and redundancy handling.

---

# RIP Configuration and Behavior

## RIPv1 Setup
- Configured basic RIP on all routers using network `10.0.0.0`.
- Disabled auto-summary to allow classless routing behavior.
- Enabled RIP updates on all interfaces.

### Routing Update Analysis
- Used `debug ip rip` on R1 to observe routing updates.
- Verified that RIP updates are sent using **broadcast traffic** (RIPv1 behavior).

---

## RIPv2 Upgrade
- Upgraded all routers to RIP version 2.
- Verified routing update behavior changed to:
  - **Multicast traffic (224.0.0.9)**

---

## RIP Routing Table Verification
- Confirmed that R1 learned routes to all subnets via RIP.
- Observed **two routes to 10.1.1.0/24** due to:
  - Equal-cost paths (ECMP behavior)
  - Multiple next-hop routers advertising the same network

- Verified RIP database using routing table inspection.

---

# OSPF Configuration and Comparison

## OSPF Deployment
- Configured OSPF process ID 1 on all routers.
- Advertised all `10.0.0.0/8` networks into area 0.

---

## Routing Behavior Changes
- After convergence:
  - RIP routes were removed from the routing table.
  - Only OSPF routes remained due to lower administrative distance compared to RIP.

- Observed that there was now **only one best path** to 10.1.1.0/24 due to OSPF cost-based selection.

---

## Link Failure Simulation
- Disabled FastEthernet 0/0 on R2.
- Expected and verified:
  - OSPF reconvergence
  - Updated routing paths on R1
  - Replacement of failed path with alternate OSPF route

---

## OSPF Database Analysis
- Compared OSPF database with RIP routing table:
  - OSPF maintains full **topology database (LSDB)**
  - RIP only maintains **distance-vector routing table**
- OSPF provides more detailed network topology awareness.

---

# Administrative Distance and Metrics

## OSPF Removal
- Removed OSPF from all routers.
- Verified fallback to RIP/EIGRP depending on configuration.

---

## Metric Analysis
- Verified routing metrics for 10.1.1.0/24 on R1.
- Observed only one active route due to:
  - Best metric selection
  - Administrative distance preference

---

## EIGRP Configuration

### Deployment
- Enabled EIGRP AS 100 on all routers.
- Disabled auto-summary.
- Advertised `10.0.0.0/8` networks.

---

## Routing Behavior with EIGRP
- Verified routing table changes:
  - RIP routes replaced by EIGRP routes due to lower administrative distance.
- Observed EIGRP metric-based selection (bandwidth + delay).

- Confirmed only one best path to 10.1.1.0/24 due to:
  - Feasible successor selection rules
  - EIGRP topology optimization

---

# Redundancy and Failover Behavior

## R5 Isolation and Recovery Design
- Disabled RIP and EIGRP on R5 initially.
- Configured redundancy to ensure connectivity if R1–R2 link fails.

### Expected Behavior
- Traffic reroutes dynamically via alternate paths (R5).
- R1 routing table updates based on topology changes.

---

## Failure Simulation
- Shut down FastEthernet 0/0 on R2.
- Verified:
  - Routing table recalculation on R1
  - Traffic rerouted through R5
  - Network remained fully reachable

---

# Loopback Interfaces

## Configuration
- Configured Loopback0 on each router:
  - `192.168.0.x/32` (where x = router number)

---

## Connectivity Verification
- Initially, PCs did not have access to loopbacks due to missing routing advertisement.

---

## EIGRP Loopback Advertisement
- Advertised `192.168.0.0/24` into EIGRP.
- Verified loopback interfaces appeared in R1 routing table.
- Confirmed successful connectivity from PC1 to R5 loopback interface.

---

# EIGRP Neighbor Relationships

## Adjacency Verification
- Verified EIGRP neighbors on R1:
  - R2
  - R5

- Confirmed successful adjacency establishment using `show ip eigrp neighbors`.

---

## Traffic Flow Verification
- Confirmed traffic from R5 to R1’s directly connected networks used FastEthernet 0/1 as expected.

---

# Passive Interfaces

## Configuration
- Configured passive interfaces on R1:
  - Loopback0
  - FastEthernet1/1 (link to R5)

---

## Impact Analysis
- Expected and confirmed:
  - No EIGRP adjacency formed over passive interfaces.
  - Routing updates suppressed on passive links.
  - Reduced unnecessary routing overhead.

---

# Technologies Used
- Cisco Packet Tracer
- Cisco IOS CLI
- RIP (RIPv1 / RIPv2)
- OSPF (Area 0)
- EIGRP (AS 100)
- Administrative Distance comparison
- Routing metrics analysis
- Loopback interfaces
- Passive-interface configuration
- Debugging tools (`debug ip rip`, `show ip eigrp neighbors`)

---

# Result
The lab successfully demonstrated:
- Differences between RIP, OSPF, and EIGRP operation,
- Broadcast vs multicast routing updates,
- Routing table convergence behavior,
- Metric-based vs distance-vector routing decisions,
- Administrative distance influence on route selection,
- Failover and redundancy behavior in dynamic routing environments,
- Loopback advertisement and reachability,
- Optimization using passive interfaces.