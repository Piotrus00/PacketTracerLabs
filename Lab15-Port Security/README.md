# Switch Security: Port Security Configuration Lab

## Overview
This lab focused on securing access-layer switch SW1 by disabling unused ports and implementing Port Security on active interfaces. The objective was to restrict unauthorized device connections, control MAC address learning behavior, and verify security enforcement using Cisco IOS Port Security features.

---

# Unused Port Security Hardening

## Disabled Interfaces
- All unused ports on SW1 were administratively shut down.
- This prevented unauthorized hosts from connecting to inactive switchports and gaining network access.

---

# Port Security Configuration

## Interface FastEthernet0/1 (Static MAC Binding)

### Configuration
- Enabled Port Security on interface Fa0/1.
- Configured maximum MAC address limit:
  - `2 MAC addresses allowed`
- Manually configured PC1’s MAC address as a **secure static entry**.

### Important Implementation Note
- Traffic between PCs was not generated prior to static MAC configuration to prevent:
  - Dynamic MAC learning issues
  - “Found duplicate mac-address” errors in Packet Tracer

### Behavior
- Interface restricted to only the configured MAC address and one additional learned address.
- Any violation beyond the allowed limit would trigger security action (depending on default violation mode).

---

## Interface FastEthernet0/2 (Default Port Security)

### Configuration
- Enabled Port Security using default settings:
  - Single MAC address limit (default behavior)
  - Dynamic MAC learning enabled

### Behavior Verification
- Generated traffic between PC1 and PC2.
- Observed MAC learning behavior on SW1.

---

# Port Security Verification

## MAC Address Learning
- Used `show port-security` to verify learned addresses on Fa0/2.
- Confirmed that PC2’s MAC address was dynamically learned by Port Security.

---

## Port Security Status Check
- Verified full Port Security configuration on both interfaces using IOS verification commands (excluding `show running-config`).

### Observations:
- Fa0/1:
  - Static secure MAC configured
  - Restricted to defined MAC addresses only

- Fa0/2:
  - Dynamic secure MAC learning enabled
  - MAC address of PC2 successfully recorded

---

# Security Behavior Summary

## Key Observations
- Static MAC configuration prevents unauthorized devices even if physically connected.
- Dynamic Port Security learns MAC addresses based on observed traffic.
- Port Security limits effectively control access at Layer 2.
- Switch enforces security policies at ingress on access ports.

---

# Technologies Used
- Cisco Packet Tracer
- Cisco IOS Port Security
- MAC Address Filtering
- Switch Port Hardening
- Access Layer Security
- `show port-security` diagnostics

---

# Result
The lab successfully demonstrated:
- Disabling unused switch ports for security hardening,
- Static and dynamic MAC address control using Port Security,
- Enforcement of MAC limits per interface,
- Verification of learned MAC addresses via Port Security tables,
- Layer 2 access control protection against unauthorized devices,
- Proper validation of secure switchport behavior without relying on full configuration output.