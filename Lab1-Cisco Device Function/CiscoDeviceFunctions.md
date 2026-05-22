# Router and Switch Configuration Lab

## Overview
This lab focused on verifying router connectivity, analyzing MAC address learning on switches, configuring interfaces, and implementing static routing in a Cisco Packet Tracer environment.

The exercise included working with routers R1–R4 and switches SW1–SW2 within the 10.10.10.0/24 and 10.10.20.0/24 networks.

---

# Tasks Completed

## Interface Verification
- Logged into routers R1, R2, R3, and R4.
- Verified which interfaces were configured within the `10.10.10.0/24` network.
- Identified and documented MAC addresses assigned to the relevant router interfaces.

---

## Connectivity Testing
- Verified connectivity between routers using ICMP echo requests (`ping`).
- Successfully tested:
  - Connectivity from R1 to R2, R3, and R4.
  - Connectivity from R2 to R3 and R4.
- Confirmed proper Layer 3 communication between network devices.

---

## MAC Address Table Analysis
### SW1
- Displayed dynamically learned MAC addresses on switch SW1.
- Verified that router MAC addresses were associated with the correct switch ports.
- Ignored unrelated dynamically learned addresses.

### SW2
- Repeated MAC address table verification on switch SW2.
- Confirmed proper MAC learning functionality across the network.

---

## MAC Address Table Management
- Cleared the dynamic MAC address table on SW1.
- Verified that the table was empty immediately after clearing.
- Observed that MAC entries were not present until new traffic was generated, demonstrating how switches dynamically learn MAC addresses based on incoming frames.

---

## Routing Table Verification
- Displayed the routing table on R1.
- Verified directly connected routes automatically added by the router.
- Analyzed route entries and their associated interfaces.

---

## Interface Configuration
- Configured IP address `10.10.20.1/24` on interface `GigabitEthernet0/1`.
- Verified the operational status of interfaces:
  - `GigabitEthernet0/0`
  - `GigabitEthernet0/1`

### Interface Activation
- Enabled interface `GigabitEthernet0/1` using the appropriate Cisco IOS commands.
- Rechecked interface statuses to confirm that the interface transitioned to the `up/up` state.

---

## Updated Routing Table Analysis
- Verified that the new directly connected network appeared in the routing table after enabling the interface.
- Confirmed automatic route installation for the `10.10.20.0/24` network.

---

## Static Route Configuration
- Configured a static route to the `10.10.30.0/24` network with next-hop address `10.10.10.2`.
- Verified successful installation of the static route in the routing table.
- Confirmed that the router could use the configured next hop for forwarding traffic toward the remote network.

---

# Technologies Used
- Cisco Packet Tracer
- Cisco IOS CLI
- Routing and Switching Fundamentals
- Static Routing
- MAC Address Table Management
- ICMP Connectivity Testing

---

# Result
The lab successfully demonstrated:
- Basic router and switch verification procedures,
- Dynamic MAC address learning behavior,
- Interface configuration and activation,
- Routing table analysis,
- Static route implementation,
- End-to-end network connectivity validation.