# Enterprise Active Directory & Group Policy Management Lab

A hands-on Windows Server infrastructure lab simulating an enterprise multi-department environment. This project demonstrates Active Directory Domain Services (AD DS) deployment, Organizational Unit (OU) structuring, Role-Based Access Control (RBAC), endpoint hardening through Group Policy Objects (GPOs), granular security filtering, and centralized policy management and verification.

---

## 1. Lab Topology & Environment

The lab consists of a Windows Server Domain Controller and a domain-joined Windows client.

| Machine / Role | Hostname | IP Address | OS / Function |
|:---|:---|:---|:---|
| Domain Controller | `DC` | `192.168.1.2` | Windows Server (AD DS, DNS, GPMC) |
| Client Workstation | `DESKTOP01` | DHCP / Static | Windows Client (Domain Member) |

**Environment Details:**
- **Domain Name:** `x.local`
- **Domain Controller FQDN:** `DC.x.local`
- **Departments:** HR, Sales, IT
- **Server Role:** Active Directory Domain Services, DNS, Group Policy Management

---

## 2. Active Directory Structure & RBAC

To simulate a real-world enterprise environment and simplify centralized administration, the directory was organized into departmental Organizational Units (OUs) and Security Groups.

### Organizational Units (OUs)
Created dedicated OUs for:
- HR
- Sales
- IT

### User Provisioning
Created test user accounts within their respective departmental OUs, including `Mohamed Zohdy` in the HR department.

### Security Groups
Created departmental security groups and assigned users according to their roles:

| Security Group | Department |
|:---|:---|
| `HR-Group` | Human Resources |
| `Sales-Group` | Sales |
| `IT-Group` | Information Technology |

This structure provides a foundation for Role-Based Access Control (RBAC) and centralized permission management.

![Active Directory OU and Group Structure](screenshots/01-ad-ou-structure.png)

---

## 3. Group Policy Implementation

Implemented multiple Group Policy Objects to enforce security restrictions, standardize workstation configurations, and simplify enterprise administration.

### A. Endpoint Hardening & User Restrictions

Configured user-based restrictions to control access to sensitive Windows features.

| Policy | Configuration | Target |
|:---|:---|:---|
| `RemoveProgramsAndFeaturesFromCPL` | Removed Programs and Features from Control Panel | HR, Sales |
| `DisablePropertiesFromContextMenu` | Removed Properties from the This PC context menu | HR |
| `DisableCMDAndRUN` | Blocked Command Prompt and Run dialog access | HR, Sales |
| `Remove Task Manager` | Disabled Task Manager for domain users | All Domain Users |

**Policy Enforcement:** Enabled the Enforced flag on the Task Manager GPO link to prevent conflicting lower-level policies from overriding the restriction.

### B. Granular Security Filtering – USB Storage Control

**Requirement:** Prevent HR employees from accessing external removable storage devices while allowing the HR Manager to retain access.

**Implementation:**
- Configured Removable Storage Access restrictions on the HR OU.
- Applied targeted Group Policy permissions and security filtering.
- Denied the HR Manager's account the `Apply Group Policy` permission to create an exception without disrupting OU inheritance.

### C. Password & Account Lockout Policies

Configured domain-wide password and account security settings through the `Default Domain Policy`.

| Security Setting | Configured Value |
|:---|:---|
| Maximum Password Age | 90 days |
| Minimum Password Length | 4 characters |
| Password Complexity | Disabled (Lab Specification) |
| Password History | Remember last 2 passwords |
| Account Lockout Threshold | 5 invalid logon attempts |
| Account Lockout Duration | 60 minutes |

*Note: These values follow the lab requirements and are not intended as production security recommendations.*

### D. Centralized Administration & Group Policy Preferences

Implemented centralized workstation management using Group Policy Preferences (GPP) and computer configuration policies.

**Local Administrator Provisioning**
- Deployed a standardized local administrator account named `itadmin` across domain workstations using Group Policy Preferences.

**IT Group Delegation**
- Added the `IT-Group` domain security group to the local `Administrators` group on domain computers using Restricted Groups / GPP.

**Desktop Shortcut Deployment**
- Automatically deployed a desktop shortcut pointing to `http://hrapp.zohdy.local` for all HR users through the `HR_URL` GPO.

**Windows Firewall Configuration**
- Created an inbound Windows Defender Firewall rule allowing ICMPv4 Echo Request (Ping) traffic across domain machines for internal network diagnostics.

![Group Policy Management Console](screenshots/02-gpmc-overview.png)

---

## 4. Policy Verification & Troubleshooting

Validated Group Policy application, inheritance, security filtering, and effective permissions on `DESKTOP01`.

Used the following tools:
- `gpupdate /force` – Forced Group Policy updates.
- `gpresult /r` – Inspected applied and denied Group Policies.
- Group Policy Management Console (GPMC) – Reviewed GPO links, enforcement, and security filtering.

### Verification & Troubleshooting Activities

**1. User Policy Verification**

Confirmed that the following policies were successfully applied to `ABANOUB\mohamed.zohdy`:
- `Remove Task Manager`
- `RemoveProgramsAndFeaturesFromCPL`
- `DisablePropertiesFromContextMenu`
- `HR_URL`

**2. Troubleshooting GPO Link States**

Identified that `DisableCMDAndRUN` initially appeared with the status `Filtering: Disabled (Link)` in `gpresult /r`.

Resolved the issue by:
- Enabling the GPO link in GPMC.
- Forcing a Group Policy refresh.
- Re-running policy verification.
- Confirming that Command Prompt and Run dialog restrictions were successfully applied.

**3. Computer Policy & Functional Testing**

Verified the following:
- Local Administrators group membership (`itadmin` and `IT-Group`).
- ICMP ping connectivity between `DC` and `DESKTOP01`.
- Password expiration and account lockout configurations.
- USB storage restrictions for HR users.
- Successful USB storage exemption for the HR Manager.

![Group Policy Verification Output](screenshots/03-gpresult-verification.png)

---

## 5. Key Skills Demonstrated

- **Windows Server Administration:** Active Directory Domain Services (AD DS) and DNS.
- **Identity & Access Management:** OU Design, User Provisioning, Security Groups, and RBAC.
- **Group Policy Management:** GPO Creation, Linking, Enforcement, Inheritance, and Security Filtering.
- **Group Policy Preferences:** Centralized Local User/Group Management and Desktop Shortcut Deployment.
- **Windows Security:** Endpoint Restrictions, Password Policies, Account Lockout, and Removable Storage Control.
- **Windows Defender Firewall:** Inbound Firewall Rule Configuration through GPO.
- **Troubleshooting & Verification:** `gpresult`, `gpupdate`, GPMC, and policy application analysis.

---

## 6. Project Objectives & Learning Outcomes

Through this lab, I gained practical experience in:

- Deploying and managing a centralized Windows Server domain environment.
- Structuring Active Directory for a multi-department organization.
- Implementing role-based access control using security groups.
- Applying security policies to specific users and departments.
- Managing Group Policy inheritance and security filtering.
- Troubleshooting policy application issues.
- Standardizing workstation configurations through centralized administration.

<<<<<<< HEAD
**Project Status:** Completed
=======
**Project Status:** Completed
>>>>>>> e7c9a7b75f1038111d53202dda0d1a7c83d6f43e
# Windows-Server-AD-GPO-Lab
