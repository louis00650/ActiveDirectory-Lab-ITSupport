# Active Directory Home Lab | IT Support

How does a new employee get the right shared drive when they sign in? I built a Windows domain in VMware Workstation to follow that process from account setup to the employee’s view in File Explorer.

**Quick tour** · [Client result](#5-shared-drive-verification) · [Identity and groups](#1-identity-and-groups) · [Drive mapping](#3-drive-mapping-and-software-deployment)

![Mapped department drive and visible folders in Windows File Explorer](https://github.com/louis00650/ActiveDirectory-Lab-ITSupport/blob/a172d3c5b20eb9daa6948085cd1686df79cfa1c3/BerryShareDrive.png)

*The Windows 11 client shows the mapped drive for a lab user. The sections below trace the settings behind that result.*

## Lab environment

| Component | Role in the lab |
| --- | --- |
| Windows Server 2025 | Domain controller running Active Directory Domain Services for `HappySystem.local` |
| Windows 11 | Domain-joined clients used to check the sign-in experience |
| File shares | Department folders and roaming profile storage |
| VMware Workstation | Virtual machines for the server and clients |

```mermaid
flowchart LR
    DC["Windows Server 2025 · AD DS"] -->|Sign-in and Group Policy| A["Windows 11 client 1"]
    DC -->|Sign-in and Group Policy| B["Windows 11 client 2"]
    A -->|Network access| F["File shares and profiles"]
    B -->|Network access| F
```

<details>
<summary>View the virtual machines</summary>

![Windows Server and Windows 11 machines in VMware Workstation](https://github.com/louis00650/ActiveDirectory-Lab-ITSupport/blob/a172d3c5b20eb9daa6948085cd1686df79cfa1c3/VmMachine.png)

</details>

## 1. Identity and groups

I organised computers, groups and departmental accounts into organisational units (OUs). The OU structure helped me choose where to link policies. I used security groups to assign access and kept distribution lists for departmental communication.

<details>
<summary>View the directory structure, groups and sample users</summary>

![Computers and departmental OUs in Active Directory Users and Computers](https://github.com/louis00650/ActiveDirectory-Lab-ITSupport/blob/a172d3c5b20eb9daa6948085cd1686df79cfa1c3/Computer.png)

![Security groups and distribution lists in the lab domain](https://github.com/louis00650/ActiveDirectory-Lab-ITSupport/blob/a172d3c5b20eb9daa6948085cd1686df79cfa1c3/Group%26DistributionList.png)

![User objects in the HR department OU](https://github.com/louis00650/ActiveDirectory-Lab-ITSupport/blob/a172d3c5b20eb9daa6948085cd1686df79cfa1c3/Users_HRDDept.png)

![User objects for IT and Sales](https://github.com/louis00650/ActiveDirectory-Lab-ITSupport/blob/a172d3c5b20eb9daa6948085cd1686df79cfa1c3/Users_ITDept_Sales.png)

</details>

## 2. Group Policy and security

I configured password history, complexity and a 180-day maximum password age as lab settings. I also created a policy to restrict removable storage. To troubleshoot a missing setting, I would check the policy link and the target user or computer before testing again after policy refresh.

<details>
<summary>View the password settings, removable storage policy and policy links</summary>

![Domain password history, maximum age and complexity settings](https://github.com/louis00650/ActiveDirectory-Lab-ITSupport/blob/a172d3c5b20eb9daa6948085cd1686df79cfa1c3/PasswordPolicy.png)

![Removable storage access policy settings](https://github.com/louis00650/ActiveDirectory-Lab-ITSupport/blob/a172d3c5b20eb9daa6948085cd1686df79cfa1c3/DisableUSB.png)

![Group Policy objects and their links in the domain](https://github.com/louis00650/ActiveDirectory-Lab-ITSupport/blob/a172d3c5b20eb9daa6948085cd1686df79cfa1c3/GroupPolicyOverview.png)

</details>

## 3. Drive mapping and software deployment

I used Group Policy Preferences to map the department share to **Y:** at sign-in. I also configured software installation policies for Google Chrome and Notepad++. The screenshots document the configuration. Verifying an installation on each client would require a separate check.

![Group Policy Preferences drive mapping for Y:](https://github.com/louis00650/ActiveDirectory-Lab-ITSupport/blob/a172d3c5b20eb9daa6948085cd1686df79cfa1c3/MapShareDrive.png)

<details>
<summary>View the software installation policy</summary>

![Application packages in the software installation policy](https://github.com/louis00650/ActiveDirectory-Lab-ITSupport/blob/a172d3c5b20eb9daa6948085cd1686df79cfa1c3/SoftwareInstallPolicy.png)

</details>

## 4. Roaming profiles

I configured a network profile path and reviewed both share and NTFS permissions on the profile folder. After test sign-ins, I found `.V6` profile folders on the server. To verify that a change follows a user across computers, I would sign out of one client and check the same setting on the other.

<details>
<summary>View the profile path, permissions and server-side folders</summary>

![Roaming user profile path policy](https://github.com/louis00650/ActiveDirectory-Lab-ITSupport/blob/a172d3c5b20eb9daa6948085cd1686df79cfa1c3/RoamingProfilesPolicy.png)

![First permissions view for the profile share](https://github.com/louis00650/ActiveDirectory-Lab-ITSupport/blob/a172d3c5b20eb9daa6948085cd1686df79cfa1c3/ADRoamingProfile2.png)

![Second permissions view for the profile folder](https://github.com/louis00650/ActiveDirectory-Lab-ITSupport/blob/a172d3c5b20eb9daa6948085cd1686df79cfa1c3/ADRoamingProfile3.png)

![Server profile directory containing .V6 folders](https://github.com/louis00650/ActiveDirectory-Lab-ITSupport/blob/a172d3c5b20eb9daa6948085cd1686df79cfa1c3/ADRoamingProfile1.png)

</details>

## 5. Shared drive verification

I signed in as a lab user and checked the [mapped drive in File Explorer](https://github.com/louis00650/ActiveDirectory-Lab-ITSupport/blob/a172d3c5b20eb9daa6948085cd1686df79cfa1c3/BerryShareDrive.png). I enabled access-based enumeration to hide folders the user could not access.

For a support ticket, I would separate two questions.

| Symptom | First checks |
| --- | --- |
| The drive is missing | Check the user’s OU, the drive mapping policy and whether the share path is reachable. |
| The drive appears but a folder is inaccessible | Check security group membership and the effective share and NTFS permissions for the affected user. |

## Key learning outcomes

- Trace a sign-in issue from the user account through policy scope to the Windows client.
- Distinguish drive visibility from permission to open a folder.
- Record what the client and server each show before closing a support case.
