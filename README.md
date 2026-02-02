# Wazuh-SIEM-SOC-Lab
End-to-end deployment and troubleshooting of a Wazuh SIEM stack on Ubuntu 22.04.
Wazuh SIEM Deployment & Troubleshooting Lab
📌 Project Overview
This project documents the successful deployment of a Wazuh SIEM (Security Information and Event Management) stack on a localized Ubuntu server. The goal was to establish a secure, mTLS-encrypted telemetry pipeline for security monitoring.

🛠️ Technical Stack
OS: Ubuntu 22.04

SIEM: Wazuh 4.10.3 (Indexer, Manager, Dashboard)

Security: Mutual TLS (mTLS), PKI Certificate Management

🔍 The "Strategic Observer" Troubleshooting Log
Problem Statement
During the automated installation, the Wazuh Indexer failed to start, returning a status of active: inactive (dead).

Root Cause Analysis (RCA)
Using journalctl and wazuh-cluster.log, I identified three critical failure points:

Directory Pathing: The installation script nested certificates inside multiple sub-directories, preventing the Indexer from locating the root-ca.pem.

Naming Mismatch: The opensearch.yml configuration was hard-coded for indexer.pem, while the generated assets were named node-1.pem.

Network Refusal: The Dashboard was attempting to connect via localhost instead of the server's static IP (172.16.102.137).

Mitigation Steps
Manual PKI Alignment: Manually reorganized the /etc/wazuh-indexer/certs/ directory and renamed cryptographic assets to match configuration requirements.

Permission Hardening: Applied strict Linux permissions (chmod 400) to private keys to satisfy the Wazuh security engine.

Network Re-routing: Modified the opensearch_dashboards.yml to point to the correct network host and adjusted SSL verification modes for the lab environment.

✅ Results
Successfully initialized the Wazuh cluster.

Indexer Status: Active (running)

Dashboard Status: Accessible via HTTPS with full communication to the Indexer node.
