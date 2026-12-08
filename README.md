# Windows Server & Active Directory Infrastructure Lab

## Project Overview

This project demonstrates the deployment and administration
of a simulated corporate IT infrastructure using Windows
Server 2022 and Windows 11 in a VMware virtual environment.

The objective was to develop practical skills in system
administration, centralized user management, network
services, access control and technical troubleshooting.

## Infrastructure Architecture

<img width="774" height="540" alt="infrastructure-topology" src="https://github.com/user-attachments/assets/8b5c3378-ad22-4a1f-bef9-4838e718c3d4" />


## Technologies Used

- Windows Server 2022
- Windows 11 Pro
- VMware Workstation
- Active Directory Domain Services (AD DS)
- Group Policy (GPO)
- DHCP
- DNS
- SMB File Sharing
- NTFS Permissions

## Infrastructure Configuration

| Component | Configuration |
|---|---|
| Domain | corp.local |
| Server IP | 192.168.10.10 |
| Subnet | 192.168.10.0/24 |
| Server OS | Windows Server 2022 |
| Client OS | Windows 11 Pro |
| File Storage | E: Drive |

## Active Directory Administration

- Installed and configured Active Directory Domain Services.
- Created a corporate domain.
- Created organizational units for HR, IT, Sales and Management.
- Created domain user accounts and security groups.
- Joined a Windows 11 client to the domain.

## DHCP and DNS

- Configured a centralized DHCP service.
- Configured DNS for domain name resolution.
- Resolved a DHCP conflict within the VMware environment.
- Verified client IP assignment and network connectivity.

## File Sharing and Access Control

- Configured departmental SMB shared folders.
- Implemented NTFS permissions using security groups.
- Restricted unauthorized access between departments.
- Tested authorized and unauthorized access to shared resources.

## Troubleshooting

During the project, several technical issues were identified
and resolved:

- DHCP conflicts between VMware and Windows Server.
- Domain joining limitations with Windows 11 Home.
- Incorrect inherited NTFS permissions.
- Unauthorized access to departmental shared folders.

## Testing and Verification

- Successful Windows 11 domain integration.
- Successful DHCP IP address assignment.
- Successful DNS name resolution.
- Verified departmental file access.
- Verified access restrictions for unauthorized users.

## Project Outcome

Successfully deployed a functional corporate lab environment
with centralized identity management, network services and
role-based access control.

## Skills Demonstrated

- System administration
- Active Directory management
- Network troubleshooting
- User and group administration
- Access control
- Infrastructure configuration
- Technical documentation

## Author

Abdul Khaliq

Network & IT Security Student at Noroff, Oslo, Norway.
