# Connectivity Troubleshooting Lab

## Overview
This lab focused on diagnosing and resolving end-to-end connectivity issues between PC1 and PC3 using ICMP-based testing tools such as `ping` and `traceroute` within a Cisco Packet Tracer environment.

The objective was to identify the point of failure in the routing path and restore full communication between the two end devices.

---

# Tasks Completed

## Connectivity Testing (Ping)
- Performed ICMP echo tests from PC1 to PC3.
- Observed that connectivity between the two hosts was not functioning as expected.
- Identified packet loss indicating a routing or intermediate device issue.

---

## Path Analysis (Traceroute)
- Executed `tracert` from PC1 to PC3.
- Analyzed hop-by-hop routing behavior.
- Determined the last reachable hop before failure occurred.
- Used traceroute results to isolate the likely location of the connectivity issue within the network path.

---

## Issue Identification
- Diagnosed the problem based on routing path analysis.
- Identified that the issue was related to incorrect or missing routing information on an intermediate router along the path between PC1 and PC3.
- Confirmed that endpoint devices were correctly configured and operational.

---

## Issue Resolution
- Corrected the identified misconfiguration on the affected router.
- Restored proper routing information to ensure packets could be forwarded toward the destination network.
- Verified that routing tables were updated accordingly after the fix.

---

## Connectivity Verification
- Re-tested connectivity from PC1 to PC3 using `ping`.
- Confirmed successful ICMP replies.
- Verified full end-to-end communication was restored.

- Re-ran `traceroute` to confirm corrected path selection and proper hop sequence.

---

# Technologies Used
- Cisco Packet Tracer
- ICMP (Ping)
- Traceroute (TTL-based path discovery)
- Cisco IOS Routing Diagnostics
- Network Troubleshooting Methodology

---

# Result
The lab successfully demonstrated:
- Use of `ping` for basic connectivity verification,
- Use of `traceroute` for fault isolation,
- Identification of routing-related failures,
- Correction of network misconfiguration,
- Restoration of full end-to-end connectivity between PC1 and PC3.