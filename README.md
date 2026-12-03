**# Linux Infrastructure \& Security Operations Home Lab**



**!\[Linux](https://img.shields.io/badge/Linux-FCC624?style=flat\&logo=linux\&logoColor=black)**

**!\[Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=flat\&logo=ubuntu\&logoColor=white)**

**!\[Wazuh](https://img.shields.io/badge/Wazuh-SIEM-blue)**

**!\[VirtualBox](https://img.shields.io/badge/VirtualBox-Virtualization-blue)**

**!\[Bash](https://img.shields.io/badge/Bash-Scripting-green)**



**## Project Overview**



**Designed and implemented a multi-machine Linux infrastructure and security monitoring environment using Ubuntu, Kali Linux, and Oracle VirtualBox.**



**This project demonstrates practical experience in Linux system administration, enterprise networking, identity and access management, security monitoring, and threat detection.**



**Developed as part of my Informatics and Security studies at Seneca Polytechnic.**



**## Key Achievements**



**- Built a three-machine virtual network.**

**- Configured static IP addressing and persistent networking.**

**- Implemented group-based access controls.**

**- Configured secure remote administration using SSH.**

**- Deployed a centralized Wazuh SIEM environment.**

**- Enrolled and monitored a Kali Linux endpoint.**

**- Detected file creation, modification, and deletion in real time.**

**- Deployed an OpenCanary honeypot.**

**- Integrated honeypot events into Wazuh.**

**- Implemented Bash-based security log monitoring.**

**- Verified manual SMTP security notification delivery.**



**## Network Architecture**



**```mermaid**

**flowchart TD**

&#x20;   **A\[Windows Host - VirtualBox]**

&#x20;   **A --> B\[Internal Network - 192.168.3.0/29]**

&#x20;   **B --> C\[Ubuntu Gateway - 192.168.3.1]**

&#x20;   **B --> D\[Ubuntu Node - 192.168.3.2]**

&#x20;   **B --> E\[Kali Linux - 192.168.3.3]**

&#x20;   **C --> F\[Wazuh SIEM]**

&#x20;   **C --> G\[OpenCanary Honeypot]**

&#x20;   **C --> H\[SSH and Access Control]**

&#x20;   **E -. Security Events .-> F**

&#x20;   **E -. Controlled Testing .-> G**

**```**



**\[View full network architecture](diagrams/network-architecture.md)**



**## Technology Stack**



**| Technology | Purpose |**

**|---|---|**

**| Ubuntu Linux | Server administration |**

**| Kali Linux | Security testing and endpoint monitoring |**

**| Oracle VirtualBox | Virtual infrastructure |**

**| Netplan | Persistent network configuration |**

**| Wazuh | Security monitoring and event analysis |**

**| OpenCanary | Honeypot and deception technology |**

**| OpenSSH | Remote administration |**

**| Bash | Security log monitoring |**

**| Git | Version control |**



**## Security Operations**



**### Centralized Security Monitoring**



**Deployed Wazuh Manager, Indexer, Dashboard, and Filebeat on the Ubuntu Gateway.**



**Successfully enrolled a Kali Linux agent and verified security event collection.**



**!\[Wazuh Dashboard](screenshots/03-wazuh-dashboard.png)**



**### File Integrity Monitoring**



**Configured real-time monitoring of protected directories and verified alerts for file creation, modification, and deletion.**



**!\[File Integrity Monitoring](screenshots/05-file-integrity-events.png)**



**### Honeypot Detection**



**Deployed an OpenCanary HTTP decoy and integrated its JSON event logs with Wazuh.**



**Successfully detected a controlled connection from Kali Linux using a custom detection rule.**



**!\[Honeypot Detection](screenshots/06-honeypot-alert.png)**



**## Identity and Access Management**



**Implemented Linux users, security groups, and restricted permissions based on the principle of least privilege.**



**| User | Protected Resource Access |**

**|---|---|**

**| Bob | Authorized |**

**| Alice | Denied |**

**| Eve | Denied |**



**!\[Access Control Validation](screenshots/08-access-denied.png)**



**## Project Documentation**



**- \[Network Architecture](diagrams/network-architecture.md)**

**- \[Security Monitoring and Detection](documentation/security-implementation.md)**

**- \[Identity and Access Management](documentation/access-control.md)**

**- \[Configuration Examples](configs/)**

**- \[Implementation Evidence](screenshots/)**



**Configuration files are sanitized, reconstructed examples based on the implemented environment.**



**## Technical Skills Demonstrated**



**- Linux System Administration**

**- TCP/IP Networking and Subnetting**

**- Security Information and Event Management**

**- File Integrity Monitoring**

**- Identity and Access Management**

**- Security Event Analysis**

**- Virtualization**

**- Infrastructure Troubleshooting**

**- Bash Scripting**

**- Technical Documentation**



**## Future Improvements**



**- Complete Gateway reboot validation.**

**- Automate security notification delivery.**

**- Expand endpoint monitoring.**

**- Develop additional detection rules.**

**- Implement incident response playbooks.**



**## Security and Ethical Disclaimer**



**All security testing was performed within an authorized virtual laboratory environment. Detection events represent controlled simulations rather than real security incidents.**



**## Author**



**\*\*Adam Chaoui\*\***



**IT Infrastructure | Cybersecurity | Security Operations**



**Greater Toronto Area, Canada**



