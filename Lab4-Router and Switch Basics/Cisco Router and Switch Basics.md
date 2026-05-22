# Cisco Router and Switch Initial Configuration Lab

## Overview
This lab focused on the initial configuration and verification of Cisco routers and switches within a Packet Tracer environment. The exercise included hostname assignment, IP addressing, switch management configuration, CDP verification, interface troubleshooting, and speed/duplex configuration.

The lab also covered troubleshooting procedures related to interface operational states and duplex mismatches.

---

# Tasks Completed

## Device Hostname Configuration
- Configured Router 1 with the hostname `R1`.
- Configured Router 2 with the hostname `R2`.
- Configured Switch 1 with the hostname `SW1`.

---

## IP Address Configuration
- Configured IP addressing on R1 according to the provided topology.
- Configured IP addressing on R2 according to the provided topology.
- Assigned the management IP address `10.10.10.10/24` to SW1.

---

## Switch Default Gateway Configuration
- Configured the default gateway on SW1 to allow connectivity to remote IP subnets through R2.
- Verified successful communication between the switch and its default gateway using ICMP ping tests.

---

## Interface Documentation
- Added appropriate interface descriptions on router and switch interfaces to identify connected devices and links.
- Improved network readability and administrative management through interface labeling.

---

# Interface Speed and Duplex Configuration

## Automatic Negotiation Verification
- Verified that the link between SW1 and R1 automatically negotiated:
  - Speed: `100 Mbps`
  - Duplex: `Full Duplex`

---

## Manual Interface Configuration
- Manually configured the interface connected to R2 with:
  - FastEthernet speed settings
  - Full duplex mode
- Verified that the interface operated correctly after manual configuration.

---

## IOS Verification
- Checked and verified the Cisco IOS version running on the switch.
- Confirmed device software information through Cisco IOS CLI commands.

---

# Cisco Discovery Protocol (CDP) Configuration

## Neighbor Discovery Verification
- Used Cisco Discovery Protocol to verify directly connected Cisco neighbors.
- Confirmed successful discovery of adjacent Cisco devices.

---

## CDP Restriction Configuration
- Configured R1 to prevent discovery of SW1 information via CDP.
- Disabled and re-enabled CDP globally on R1 to flush the CDP cache.
- Verified that SW1 was no longer visible from R1 through CDP neighbor discovery.

---

# Switch Interface Troubleshooting

## Interface Status Verification
- Verified the operational state of the switch port connected to R2 using:
  - `show ip interface brief`
- Confirmed that the interface initially displayed:
  - `Status: up`
  - `Protocol: up`

---

## Administrative Shutdown Testing
- Administratively shut down the interface connected to R2.
- Verified that the interface state changed to:
  - `administratively down/down`
- Re-enabled the interface and restored operational connectivity.

---

## Duplex Mismatch Testing
- Configured SW1 to operate in half duplex mode while R2 remained in full duplex.
- Verified the impact of duplex mismatch conditions on interface operation and communication stability.
- Restored the interface configuration back to full duplex operation.

---

## Speed Configuration Testing
- Changed the switch interface speed to `10 Mbps`.
- Verified whether the interface remained operational after the speed modification.
- Checked the operational status of the corresponding interface on R2.
- Analyzed interface behavior under mismatched speed and duplex conditions.

---

# Technologies Used
- Cisco Packet Tracer
- Cisco IOS CLI
- Cisco Discovery Protocol (CDP)
- Interface Speed and Duplex Configuration
- Switch Management Configuration
- Network Troubleshooting
- ICMP Connectivity Testing

---

# Result
The lab successfully demonstrated:
- Initial router and switch configuration procedures,
- IP addressing and management configuration,
- CDP neighbor discovery and restriction,
- Interface speed and duplex negotiation,
- Administrative interface management,
- Troubleshooting duplex mismatches and interface states,
- Verification of operational network connectivity.