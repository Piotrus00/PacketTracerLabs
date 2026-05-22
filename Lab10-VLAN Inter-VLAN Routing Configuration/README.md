# VTP, VLANs, Trunking and Inter-VLAN Routing Lab

## Overview
This lab focused on VLAN creation and propagation using VTP, trunk configuration between switches, access port assignment, and multiple inter-VLAN routing methods including router-on-a-stick, separate physical interfaces, and Layer 3 switching.

The topology included three switches (SW1–SW3), a router (R1), and end devices in Engineering and Sales VLANs.

---

# VTP and VLAN Configuration

## Initial State Verification
- Verified SW1 VLAN database was empty (factory default state).
- Confirmed no pre-existing VLANs were configured.

---

## Trunk Configuration
- Configured trunk links between SW1, SW2, and SW3.
- Verified trunking mode on inter-switch links.
- Ensured VLAN tagging was enabled for inter-switch communication.

---

## VTP Configuration
- Configured SW1 as VTP Server in domain:
  - `Flackbox`

- Configured SW2 to **not synchronize VLAN database** with SW1.
- Configured SW3 as VTP Client:
  - Successfully learned VLANs from SW1
  - VLAN configuration was not manually editable on SW3

---

## VLAN Creation
- Created VLANs across the network:
  - Engineering VLAN (Eng)
  - Sales VLAN
  - Native VLAN 199

- Verified VLAN propagation:
  - SW1 → SW3 (via VTP)
  - SW2 remained isolated as intended

---

## VLAN Verification
- Confirmed VLANs existed in VLAN databases on:
  - SW1
  - SW2
  - SW3 (via VTP learning)

---

## Native VLAN Security
- Configured trunk links to use VLAN 199 as the native VLAN.
- Improved security by separating untagged traffic from user VLANs.

---

## Access Port Configuration
- Assigned switchports connected to PCs to correct VLANs:
  - Engineering PCs → VLAN Eng
  - Sales PCs → VLAN Sales

---

## VLAN Connectivity Verification
- Verified successful intra-VLAN communication:
  - Eng1 ↔ Eng3 connectivity confirmed
  - Sales1 ↔ Sales3 connectivity confirmed

---

# Inter-VLAN Routing – Option 1: Separate Router Interfaces

## Configuration
- Configured R1:
  - FastEthernet0/0 → Engineering VLAN gateway
  - FastEthernet0/1 → Sales VLAN gateway

- Configured SW2 to use R1 as default gateway for routing between VLANs.

---

## Verification
- Confirmed:
  - Eng1 could reach R1 VLAN interface (VLAN 20 gateway)
  - Eng1 could communicate with Sales1 (inter-VLAN routing successful)

---

## Cleanup
- Shut down FastEthernet0/1 on R1 after testing.

---

# Inter-VLAN Routing – Option 2: Router-on-a-Stick

## Configuration
- Configured subinterfaces on R1 FastEthernet0/0:
  - Tagged subinterfaces for Engineering and Sales VLANs
  - 802.1Q encapsulation applied

- Configured SW2 trunk link to R1.

---

## Verification
- Confirmed:
  - Eng1 reached R1 subinterface gateway
  - Eng1 communicated with Sales1 successfully

---

## Cleanup
- Shut down FastEthernet0/0 on R1 after testing.

---

# Inter-VLAN Routing – Option 3: Layer 3 Switch

## Layer 3 Switching Enablement
- Enabled IP routing on SW2.
- Configured Switched Virtual Interfaces (SVIs):
  - Engineering VLAN SVI
  - Sales VLAN SVI

---

## Verification
- Confirmed:
  - Eng1 could reach SW2 SVI interface
  - Eng1 successfully communicated with Sales1 via SW2 routing

---

# Technologies Used
- Cisco Packet Tracer
- VLAN Configuration
- VTP (Server / Client / Transparent behavior)
- Trunking (802.1Q)
- Native VLAN Security (VLAN 199)
- Inter-VLAN Routing:
  - Router with separate interfaces
  - Router-on-a-stick
  - Layer 3 switch (SVIs)
- Access port configuration

---

# Result
The lab successfully demonstrated:
- VLAN creation and propagation using VTP,
- Trunk configuration and native VLAN security hardening,
- Proper VLAN assignment to access ports,
- Multiple inter-VLAN routing architectures,
- End-to-end connectivity validation across VLAN boundaries,
- Comparison of routing efficiency between router-based and Layer 3 switch-based solutions.