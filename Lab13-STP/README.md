# Spanning Tree (STP / RPVST+) Configuration Lab

## Overview
This lab focused on verifying and optimizing Spanning Tree Protocol behavior in a campus network. The configuration included migrating to RPVST+, root bridge selection tuning, edge port protection, and root bridge security to ensure loop-free and resilient Layer 2 forwarding.

---

# Spanning Tree Version Verification

## Initial State
- Verified the current Spanning Tree Protocol version in use across the switching domain.
- Confirmed default STP behavior prior to optimization.

---

## RPVST+ Configuration

## Protocol Upgrade
- Configured the campus network to use **Rapid Per-VLAN Spanning Tree Plus (RPVST+)**.
- Enabled faster convergence in the event of:
  - Switch failure
  - Link failure

---

## Benefits Observed
- Reduced convergence time compared to legacy STP.
- Faster recalculation of spanning tree topology after failures.
- Improved network resilience at Layer 2.

---

# Root Bridge Configuration

## Root Bridge Optimization
- Configured switch priorities to ensure optimal root bridge placement.
- Ensured that traffic between PCs and the Internet follows the **shortest Layer 2 path**.

---

## Path Optimization Behavior
- Verified that:
  - Primary traffic flows through the intended core/distribution switch.
  - Secondary path is automatically selected in case of failure.

---

## Failover Behavior
- Confirmed that if a core or distribution switch fails:
  - Spanning Tree reconverges
  - Traffic is rerouted via the next shortest available path
- No changes were made to Layer 3 configuration (HSRP remained unchanged).

---

# Port Configuration for End Hosts

## Edge Port Optimization
- Configured end-host switchports as **edge ports (PortFast enabled)**.
- Ensured immediate transition to forwarding state when link becomes active.

---

## Loop Prevention Protection
- Enabled safeguards to detect unintended switch connections.
- Configured ports to:
  - Automatically shut down if a switch is detected on the access port
  - Prevent Layer 2 loop formation caused by mis-cabling or unauthorized devices

---

## Behavior Verification
- Confirmed:
  - End-host ports enter forwarding state instantly
  - Ports block or err-disable when a switch is connected downstream

---

# Root Bridge Protection

## Security Hardening
- Implemented controls to prevent unauthorized root bridge election changes.
- Ensured that no external or misconfigured switch can become root bridge.

---

## Protection Mechanisms Used
- Root Guard / Bridge Priority enforcement
- Root bridge priority locking on designated core switch

---

## Result
- Verified that:
  - Root bridge remains stable
  - No unintended topology changes occur due to rogue switches

---

# Technologies Used
- Cisco Packet Tracer
- Spanning Tree Protocol (STP)
- Rapid PVST+ (RPVST+)
- Root Bridge Selection and Priority Control
- PortFast (Edge Ports)
- BPDU Guard / Loop Prevention Mechanisms
- Layer 2 Redundancy Design

---

# Result
The lab successfully demonstrated:
- Migration to Rapid PVST+ for faster convergence,
- Root bridge optimization for efficient traffic flow,
- Edge port configuration for end devices,
- Protection against Layer 2 loops and rogue switches,
- Root bridge security enforcement,
- Stable and resilient campus Layer 2 topology design.