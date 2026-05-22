# RIP and EIGRP Internet Connectivity Lab

## Overview
This lab focused on configuring RIP v2 and EIGRP AS 100 in a multi-router environment while controlling route advertisement to prevent internal networks from being leaked to an external service provider network (`203.0.113.0/24`). The exercise also included default routing to the Internet and protocol interaction analysis.

---

# RIP Configuration and Verification

## RIPv2 Deployment
- Enabled RIPv2 on all routers.
- Configured RIP to advertise all internal networks except `203.0.113.0/24`.
- Disabled automatic route summarization to ensure accurate subnet propagation.

---

## Routing Table Verification
- Verified that all routers learned internal routes dynamically via RIP.
- Confirmed that all expected `10.x.x.x` networks were present in routing tables.
- Verified end-to-end connectivity:
  - PC1 successfully communicated with PC3.

---

## Internet Route Control (RIP)
- Ensured that internal routes were **not advertised to the Service Provider** at `203.0.113.2`.
- Verified correct separation between internal routing domain and external ISP network.

---

## Default Route Configuration
- Configured a static default route on R4 pointing to the Internet via:
  - Next-hop: `203.0.113.2`

---

## Internet Route Propagation
- Verified that R4 propagated the default route to other routers using RIP.
- Confirmed that all routers learned a path to the Internet dynamically.
- Verified routing tables contained a default route (`0.0.0.0/0`) pointing toward R4.

---

# EIGRP Configuration and Behavior

## EIGRP AS 100 Setup
- Enabled EIGRP on all routers using Autonomous System 100.
- Configured EIGRP to advertise all internal networks except `203.0.113.0/24`.
- Ensured proper network statements covering internal address space.

---

## Adjacency Verification
- Verified that all routers successfully formed EIGRP neighbor adjacencies.
- Confirmed stable neighbor relationships using EIGRP topology exchange.

---

## Routing Protocol Interaction

### Expected Behavior
- EIGRP routes are preferred over RIP routes due to lower administrative distance.
- Internal `10.x.x.x` networks are expected to be learned via **EIGRP only**.

### Verification Results
- Confirmed that routing tables selected:
  - EIGRP-learned routes for internal networks
  - RIP routes were either:
    - Not installed, or
    - Replaced due to higher administrative distance

- Confirmed that no internal routes were leaked to the ISP network.

---

## Routing Table Analysis
- Verified that:
  - EIGRP was the dominant routing protocol for internal topology
  - RIP was secondary and did not override EIGRP paths
  - Default route was used for Internet-bound traffic

---

# Internet Connectivity Verification
- Confirmed all routers had a valid route to `203.0.113.0/24`.
- Verified Internet-bound traffic was forwarded correctly via R4.
- Ensured internal networks remained isolated from ISP routing domain.

---

# Technologies Used
- Cisco Packet Tracer
- Cisco IOS CLI
- RIP v2 (Dynamic Routing)
- EIGRP AS 100
- Static Default Routing
- Administrative Distance Behavior
- ISP Border Routing Concepts
- Route Filtering (implicit via configuration design)

---

# Result
The lab successfully demonstrated:
- Dual-protocol routing environment (RIP + EIGRP),
- Proper control of route advertisement toward an ISP,
- Default route propagation across a RIP domain,
- EIGRP preference over RIP in routing decisions,
- Secure separation between internal and external networks,
- Full end-to-end connectivity between internal hosts and Internet gateway.