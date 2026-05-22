# Basic HSRP Configuration and Failover Lab

## Overview
This lab focused on implementing Hot Standby Router Protocol (HSRP) for first-hop redundancy in the `10.10.10.0/24` network. The configuration ensured gateway availability, load resiliency, and seamless failover between two routers.

The lab also validated virtual IP behavior, MAC address abstraction, and active/standby role transitions under failure conditions.

---

# HSRP Basic Configuration

## Initial Setup
- Configured HSRP on both routers for the `10.10.10.0/24` subnet.
- Assigned virtual gateway IP:
  - `10.10.10.1`
- Verified HSRP initialization and state transitions.

---

## Active Router Verification
- Allowed HSRP to converge.
- Identified the active router based on HSRP state:
  - One router assumed **Active role**
  - The other entered **Standby state**

---

## Gateway Connectivity Testing
- Verified PC connectivity to virtual gateway:
  - Successfully pinged `10.10.10.1`
- Confirmed PCs used HSRP virtual IP as default gateway.

---

## Upstream Connectivity Test
- Verified end-to-end connectivity through HSRP gateway:
  - Successfully pinged external ISP device `203.0.113.1`
- Confirmed proper routing via active HSRP router.

---

## MAC Address Analysis

### Physical Interface MAC
- Identified MAC address of active router’s physical interface.
- Confirmed it belongs to the actual hardware interface.

### Virtual HSRP MAC
- Verified HSRP virtual MAC address:
  - Automatically generated based on HSRP group ID.
- Confirmed format consistent with:
  - `0000.0c07.acXX`

### PC Gateway Behavior
- Verified PCs used the **virtual MAC address** instead of physical router MAC.
- Confirmed abstraction of gateway via HSRP virtual interface.

---

# Priority and Preemption Configuration

## R1 Preferred Router
- Configured HSRP priority on R1 using a single command.
- Enabled preemption to ensure R1 becomes preferred active router.

---

## Active Router Verification
- Verified that R1 became the active router after priority change.
- Confirmed immediate role transition without reboot.

---

# HSRP Failover Testing

## Continuous Ping Test
- Initiated continuous ping from PC1 to:
  - `10.10.10.1`
- Observed stable connectivity prior to failure event.

---

## Router Failure Simulation
- Saved configuration on R1.
- Rebooted R1 to simulate failure.

### Observations:
- Temporary packet loss occurred during failover.
- R2 transitioned from standby to active state.
- HSRP ensured uninterrupted gateway availability.

---

## Failover Verification
- Confirmed R2 became active router during R1 outage.
- Verified continuity of network connectivity during transition.

---

## Recovery and Preemption Behavior
- Waited for R1 to fully reboot.
- Observed HSRP preemption behavior:
  - R1 reclaimed **active role automatically**
  - R2 returned to **standby state**

---

## Final Ping Analysis
- Stopped continuous ping on PC1.
- Observed brief packet loss during:
  - R1 failure transition
  - R1 recovery and preemption takeover

---

# Technologies Used
- Cisco Packet Tracer
- Hot Standby Router Protocol (HSRP)
- First-Hop Redundancy Protocols (FHRP)
- Virtual IP and MAC Addressing
- Preemption and Priority Control
- ICMP Connectivity Testing
- Failover Simulation

---

# Result
The lab successfully demonstrated:
- HSRP virtual gateway configuration,
- Active/standby router role selection,
- Virtual MAC address behavior,
- Seamless gateway redundancy for end hosts,
- Preemption-based priority control,
- Network resilience during router failure and recovery,
- Minimal packet loss during failover transitions.