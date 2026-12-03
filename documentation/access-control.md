\# Linux Identity and Access Management



\## Overview



Implemented group-based access control within a Linux environment to protect sensitive directories and monitoring logs from unauthorized users.



\## User Management



Three test accounts were configured to demonstrate different access privileges.



| User | Role | Protected File Access |

|---|---|---|

| Bob | Authorized security user | Allowed |

| Alice | Unauthorized test user | Denied |

| Eve | Unauthorized test user | Denied |



\## File and Directory Permissions



Protected directories:



\- /shared

\- /Logs



| Resource | Ownership | Permissions |

|---|---|---|

| Protected directories | root:DEFEND | 770 |

| Protected files | root:DEFEND | 660 |



Access was restricted to the owner and authorized security group.



!\[File Permissions](../screenshots/07-file-permissions.png)



\## Access Validation



Bob successfully accessed and modified protected files.



Alice and Eve received permission-denied errors when attempting to access restricted resources.



!\[Unauthorized Access Denied](../screenshots/08-access-denied.png)



\## SSH Remote Administration



Configured OpenSSH on the Ubuntu Gateway.



Verified remote access from Kali Linux and Ubuntu Node while maintaining group-based file permissions.



Bob's authorized SSH key was restricted to the Kali source address.



!\[SSH Access](../screenshots/09-ssh-access.png)



\## Security Principles Demonstrated



\- Principle of least privilege

\- Group-based access control

\- Linux discretionary access control

\- Secure remote administration

\- User authentication

\- Security control validation



\## Outcome



Successfully demonstrated that authorized users could perform their assigned tasks while unauthorized users were prevented from accessing protected resources.



All access testing was performed in a controlled virtual lab environment.



