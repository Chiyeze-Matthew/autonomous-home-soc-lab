# autonomous-home-soc-lab
Self-hosted SOC lab integrating Wazuh 5.0 SIEM/FIM, NetAlertX LAN asset discovery, Grafana dashboards, and a custom Python + Ollama (Llama 3.2) service for automated Tier-1 AI alert triage.

# 🛡️ Autonomous Home SOC Lab: Wazuh 5.0, NetAlertX, Grafana & Local Ollama AI

<img width="1705" height="980" alt="image" src="https://github.com/user-attachments/assets/62f0c48c-1505-487c-a21c-725447b181be" />


## Executive Summary
Designed and deployed an end-to-end, self-hosted **Security Operations Center (SOC)** on Ubuntu Linux to automate endpoint threat detection, File Integrity Monitoring (FIM), LAN asset discovery, and **AI-driven Tier-1 alert triage**—eliminating external cloud API costs and keeping sensitive telemetry 100% on-premises.

---

## Architecture & Data Flow
```text
[Windows Endpoint (FIM & Sysmon)] ──▶ [Wazuh 5.0 Manager & OpenSearch]
                                                   │
                                      ┌────────────┴────────────┐
                                      ▼                         ▼
[LAN Devices] ─▶ [NetAlertX] ──▶ [Grafana Dashboard] ◀── [Python Triage Daemon]
                  (GraphQL)       (Unified SOC View)            │
                                                                ▼
                                                    [Ollama LLM (llama3.2:1b)]
```

---

## Repository Structure
```text
autonomous-home-soc-lab/
├── assets/
│   └── grafana-soc-dashboard.png     # Unified 3-panel Grafana SOC view
├── grafana/
│   ├── docker-compose.yml            # Host-networked Grafana container config
│   └── soc-dashboard.json            # Exported Grafana dashboard JSON
├── netalertx/
│   └── docker-compose.yml            # NetAlertX ARP scanner container config
├── ollama-soc/
│   ├── forwarder.py                  # Python SIEM-to-Ollama triage service
│   └── ollama-soc.service            # Persistent Linux systemd unit file
└── README.md
```

---

## Key Engineering Highlights
* **Real-Time Endpoint & File Integrity Monitoring (Wazuh 5.0):** Configured custom `<syscheck>` policies on a Windows host (`Wazuh_Test`) with real-time change reporting, alongside TLS/SAN certificate provisioning across bridged VMware networking.
  <img width="1647" height="896" alt="image" src="https://github.com/user-attachments/assets/1813724a-9318-4b36-9c5b-2a32b70b825f" />

* **Automated Network Asset Discovery (NetAlertX):** Deployed a host-networked Docker container performing scheduled Layer-2 ARP scans (`arp-scan`) to detect unauthorized devices and MAC randomization across the local subnet.
<img width="1624" height="875" alt="image" src="https://github.com/user-attachments/assets/8757dc89-5f3f-4750-b60f-f657894c9dc1" />

* **Custom AI Alert Triage Pipeline (Python + Ollama):** Engineered a persistent `systemd` service (`ollama-soc.service`) that polls Wazuh OpenSearch indices (`wazuh-findings-v5-*` & `wazuh-states-fim-files-*`), feeds raw JSON telemetry to a local **Llama 3.2** model, and serves structured 3-bullet incident summaries via a REST endpoint.
* **Single-Pane-of-Glass Visualization (Grafana):** Integrated OpenSearch and Infinity (GraphQL/REST) data sources into a unified dashboard displaying live network assets, raw security events, and automated AI triage recommendations.

---

## Skills & Technologies Demonstrated
* **SIEM / EDR:** Wazuh 5.0 (Manager, Indexer, Dashboard, FIM, OpenSearch)
* **Network Security:** NetAlertX, Layer-2 ARP Scanning, VMware Bridged Networking, TLS/PKI SAN Certificates
* **AI & Automation:** Python 3, Ollama (`llama3.2:1b`), REST & GraphQL APIs, Linux `systemd` Daemons
* **Infrastructure & Observability:** Ubuntu Linux, Docker, Docker Compose, Grafana

---

## Challenges Solved (Troubleshooting Log)
* **Wazuh 5.0 PKI & Enrollment Tokens:** Resolved `ERROR 9025` after migrating from NAT to Bridged networking by reissuing `remoted` and `apid` certificates with updated Subject Alternative Names (`SAN`) via `wazuh-manager-resolve-credentials`.
* **Schema & Data Stream Migration:** Adapted queries from legacy Wazuh 4.x `wazuh-alerts-*` indices to Wazuh 5.0's ECS-aligned `.ds-wazuh-findings-v5-*` and `wazuh-states-fim-files-*` indices.
