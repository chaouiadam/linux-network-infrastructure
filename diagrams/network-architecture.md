# Network Architecture



## Virtual Environment



The infrastructure consists of three virtual machines deployed using Oracle VirtualBox.



```mermaid

flowchart TD

    A[Windows Host - VirtualBox]

    A --> B[Internal Network - 192.168.3.0/29]

    B --> C[Ubuntu Gateway - 192.168.3.1]

    B --> D[Ubuntu Node - 192.168.3.2]

    B --> E[Kali Linux - 192.168.3.3]

    C --> F[Wazuh SIEM]

    C --> G[OpenCanary Honeypot]

    C --> H[SSH and Access Control]

    E -. Security Events .-> F

    E -. Controlled HTTP Testing .-> G

```



## IP Addressing



| Machine | IP Address | Role |

|---|---|---|

| Ubuntu Gateway | 192.168.3.1/29 | Central security server |

| Ubuntu Node | 192.168.3.2/29 | Network client |

| Kali Linux | 192.168.3.3/29 | Security testing and monitoring |



- Network: 192.168.3.0/29

- Subnet mask: 255.255.255.248

- Broadcast: 192.168.3.7

- Network type: VirtualBox Internal Network

- Additional NAT adapters provide outbound connectivity.



## Security Controls



- Linux group-based access control

- Restricted file and directory permissions

- SSH remote administration

- Wazuh security monitoring

- Real-time file integrity monitoring

- OpenCanary HTTP decoy

- Security log analysis and email reporting



## Validation and Limitations



Ubuntu Node networking was verified after reboot.

The final Gateway reboot test was not performed.



All security simulations were conducted within an

authorized, isolated virtual lab environment.

