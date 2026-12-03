\# Security Monitoring and Detection



\## 1. Wazuh SIEM Deployment



Deployed Wazuh 4.12 on an Ubuntu Gateway to provide centralized security monitoring and event analysis.



\### Components



\- Wazuh Manager

\- Wazuh Indexer

\- Wazuh Dashboard

\- Filebeat

\- Wazuh Agent on Kali Linux



All central services were verified as active, and the Kali agent successfully communicated with the manager.



!\[Wazuh Dashboard](../screenshots/03-wazuh-dashboard.png)



\## 2. File Integrity Monitoring (FIM)



Configured real-time monitoring of two protected directories:



\- /shared

\- /Logs



Successfully generated and detected the following events:



| Event | Wazuh Rule ID |

|---|---|

| File creation | 554 |

| File modification | 550 |

| File deletion | 553 |



Events were successfully indexed and displayed in the Wazuh Dashboard.



!\[File Integrity Events](../screenshots/05-file-integrity-events.png)



\## 3. OpenCanary Honeypot



Deployed an OpenCanary HTTP decoy within the isolated virtual network.



\### Configuration



\- IP address: 192.168.3.1

\- Port: 8081

\- Protocol: HTTP

\- Logging format: JSON

\- Service management: systemd



A controlled HTTP request from Kali Linux generated a detection event.



The event was collected by Wazuh and matched custom rule 100100 with severity level 8.



!\[Honeypot Detection](../screenshots/06-honeypot-alert.png)



\## 4. Security Log Monitoring



Implemented a Bash monitoring utility that:



\- Scans protected monitoring files.

\- Identifies FAIL and FAILURE entries.

\- Records timestamps and matching lines.

\- Generates private notification reports.



Email delivery was successfully tested manually using SMTP with STARTTLS.



\## 5. Security Testing Scope



All testing was performed within an authorized virtual lab environment.



Detection events represent controlled simulations, not real security breaches.



\## 6. Limitations and Future Improvements



\- Complete final Gateway reboot validation.

\- Automate email notification delivery.

\- Expand endpoint monitoring.

\- Develop additional detection rules.

\- Create incident response procedures.



