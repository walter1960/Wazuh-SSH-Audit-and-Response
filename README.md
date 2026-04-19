# Wazuh SSH Security Audit & Active Response

## Project Overview
This repository focuses on the security monitoring and proactive protection of SSH services using the Wazuh SIEM/XDR platform. The project demonstrates the detection of brute-force attacks, unauthorized access attempts, and the integration of automated active response mechanisms (e.g., firewall policy updates) to mitigate authentication-based threats in real-time.

## Technical Objectives
- **Authentication Monitoring**: Track successful and failed SSH login attempts across the infrastructure.
- **Threat Detection**: Identify brute-force patterns and anomalous authentication behavior.
- **Active Response Integration**: Automatically block malicious IP addresses via host-based firewalls (iptables/nftables) upon detection of attack patterns.

## Implementation Details

### 1. Security Evidence & Audit Dashboard
- **Location**: `evidence/`
- **Focus**: Detailed screenshots of the Wazuh dashboard capturing SSH login failures, brute-force alerts, and the automated triggering of firewall blocks (Active Response).

## Key Outcomes
- Implementation of automated SSH brute-force protection across monitored nodes.
- Centralized visibility into remote access patterns and security anomalies.
- Reduction of the attack surface through real-time, event-driven firewall orchestration.

---
*Technical Portfolio: Cybersecurity Engineering & Network Security*
