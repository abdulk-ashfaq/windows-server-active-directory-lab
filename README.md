
# Windows Server & Active Directory Infrastructure Lab

## Project Overview

This project demonstrates the deployment and administration of a simulated corporate IT infrastructure using Windows Server 2022 and Windows 11 in a VMware virtual environment.

The objective was to develop practical skills in system administration, centralized user management, network services, access control and technical troubleshooting.

## Infrastructure Architecture

![Infrastructure Architecture](diagrams/infrastructure-topology.png)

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
| Client IP | 192.168.10.106 |
| Network | 192.168.10.0/24 |
| Server OS | Windows Server 2022 |
| Client OS | Windows 11 Pro |
| Storage | E: Drive |

## 1. Active Directory Administration

Installed and configured Active Directory Domain Services to provide centralized identity and user management.

- Created the corp.local domain.
- Created four departmental organizational units.
- Created domain user accounts.
- Joined a Windows 11 Pro client to the domain.

### Organizational Units and User Accounts

![Active Directory OUs](screenshots/active-directory-ous.png)

*Figure 1: Departmental organizational units and user accounts.*

### Security Groups

Created departmental security groups to simplify resource access management.

- GG-HR
- GG-IT
- GG-Sales
- GG-Management

![Security Groups](screenshots/security-group.png)

*Figure 2: Departmental Active Directory security groups.*

## 2. DHCP Configuration

Configured a centralized DHCP service to automatically assign IP addresses to network clients.

Resolved a DHCP conflict between VMware and Windows Server.

![DHCP Configuration](screenshots/dhcp-scope-and-leases.png)

*Figure 3: DHCP lease showing IP address 192.168.10.106 assigned to Client.corp.local.*

## 3. DNS Configuration

Configured internal DNS services to support Active Directory and domain name resolution.

![DNS Configuration](screenshots/dns-configuration.png)

*Figure 4: Internal DNS zone and server and client host records.*

## 4. File Server and Storage Configuration

Configured a dedicated storage drive for departmental resources.

### Departmental Storage Structure

Created separate folders for HR, IT, Sales and Management.

![Departmental Folders](screenshots/departmental-folders.png)

*Figure 5: Departmental storage structure on the E: drive.*

### SMB File Sharing

Configured departmental SMB network shares to provide centralized access to company resources.

![SMB Shares](screenshots/shared-folders.png)

*Figure 6: Departmental SMB shares configured on Windows Server.*

## 5. NTFS Permissions and Access Control

Implemented group-based access control to restrict unauthorized access to departmental resources.

- Disabled permission inheritance where required.
- Removed unnecessary access permissions.
- Assigned Modify permissions to departmental security groups.
- Maintained administrative and SYSTEM access.

![NTFS Permissions](screenshots/ntfs-permissions.png)

*Figure 7: Explicit NTFS permissions assigned to the HR security group.*

## 6. Testing and Verification

Access control was tested using departmental domain user accounts.

### Authorized Access

![Access Granted](screenshots/access-granted.png)

*Figure 8: Successful access to an authorized departmental resource.*

### Unauthorized Access

![Access Denied](screenshots/access-denied.png)

*Figure 9: Access denied when attempting to access an unauthorized departmental resource.*

## 7. Troubleshooting and Problem Resolution

| Issue | Resolution |
|---|---|
| DHCP conflict | Resolved conflicting VMware and Windows Server DHCP services. |
| Domain joining limitation | Used Windows 11 Pro instead of Windows 11 Home. |
| Incorrect NTFS permissions | Disabled inheritance and reviewed existing permissions. |
| Unauthorized folder access | Corrected security group permissions and retested access. |

## 8. Project Outcomes

- Deployed a functional simulated corporate IT infrastructure.
- Implemented centralized identity management.
- Configured DHCP and DNS services.
- Implemented departmental file sharing.
- Configured group-based access control.
- Verified authorized and unauthorized resource access.
- Developed practical troubleshooting and documentation skills.

## Skills Demonstrated

- Windows Server Administration
- Active Directory Administration
- User and Group Management
- DHCP and DNS Configuration
- Network Troubleshooting
- SMB File Sharing
- NTFS Permissions
- Role-Based Access Control
- Technical Troubleshooting
- Infrastructure Documentation

## Author
## Full Project Documentation

The complete technical report includes detailed
infrastructure configuration, implementation,
screenshots, troubleshooting and verification results.

[View Full Project Report (PDF)](documentation/windows-server-project-report.pdf)

**Abdul Khaliq**

Network & IT Security Student at Noroff, Oslo, Norway.

[LinkedIn](https://www.linkedin.com/in/abdul-khaliq-ashfaq/)
