# Cisco DHCP Client and Server Configuration Lab

## Overview
This lab focused on DHCP operations in a Cisco Packet Tracer environment, including DHCP client configuration on a router WAN interface, DHCP server configuration on a router, and integration with an external DHCP server using relay functionality.

The topology included R1, internal PCs in the `10.10.10.0/24` network, and an external DHCP/DNS server at `10.10.20.10`.

---

# DHCP Client Configuration (R1 WAN Interface)

## WAN DHCP Setup
- Configured R1 FastEthernet0/0 (outside interface) to obtain an IP address via DHCP from the Internet Service Provider.
- Interface successfully received a dynamically assigned public IP address.

---

## DHCP Server Verification (ISP)
- Verified that R1 obtained its IP configuration from an external DHCP server.
- Identified the DHCP server address as the Service Provider gateway device (upstream ISP router).

---

# DHCP Server Configuration (R1 Internal Network)

## DHCP Scope Configuration
- Enabled DHCP service on R1 for the internal subnet `10.10.10.0/24`.
- Configured DHCP pool with exclusions:
  - Reserved `10.10.10.1 – 10.10.10.10` for servers and printers.
- Configured DNS server option:
  - `10.10.20.10`

---

## Client Configuration
- Configured PCs as DHCP clients via:
  - Desktop → IP Configuration → DHCP
- Verified automatic assignment of:
  - IP address
  - Subnet mask
  - Default gateway
  - DNS server

---

## DHCP Functionality Verification
- Confirmed PCs successfully received IP configuration from R1 DHCP service.
- Verified DNS resolution capability using hostname:
  - `DNSserver`
- Confirmed successful ICMP connectivity to DNS server after name resolution.

---

## DHCP Lease Verification
- Verified on R1 that both PCs successfully received DHCP leases.
- Confirmed correct allocation within defined scope and exclusion range.

---

## DHCP Cleanup
- Removed DHCP server configuration from R1.
- Released IP addresses on PCs using:
  - `ipconfig /release`
- Attempted renewal using:
  - `ipconfig /renew`
- Verified that PCs could no longer obtain addresses from R1 after service removal.

---

# External DHCP Server Configuration

## Problem Identification
- Observed that PCs were not receiving IP addresses from external DHCP server (`10.10.20.10`).
- Root cause:
  - DHCP broadcasts do not cross routers (no relay configured).

---

## DHCP Relay Configuration
- Configured DHCP relay (IP helper) on R1 LAN interface.
- Directed DHCP broadcast requests to:
  - `10.10.20.10`

---

## DHCP Relay Verification
- Verified PCs successfully obtained IP addresses from external DHCP server.
- Confirmed correct assignment for:
  - IP address
  - Default gateway
  - DNS configuration

---

# Technologies Used
- Cisco Packet Tracer
- Cisco IOS DHCP Client
- Cisco IOS DHCP Server
- DHCP Relay Agent (`ip helper-address`)
- DNS Integration
- ICMP Connectivity Testing
- Network Troubleshooting

---

# Result
The lab successfully demonstrated:
- DHCP client configuration on router WAN interfaces,
- DHCP server configuration with exclusions and DNS options,
- Client-side DHCP operation in Packet Tracer PCs,
- DHCP lease verification on Cisco devices,
- DHCP relay configuration for external DHCP servers,
- Cross-network DHCP communication using relay agents,
- End-to-end validation of IP assignment and DNS resolution.