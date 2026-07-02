# Active-Directory-Basics-Lab
This Lab shows the lifecycle of of building and managing a small, themed Active Directory environment using both Server Manager and PowerShell, with two domains: superfriends.local and legionofdoom.local.

On the taskbar, I click the Windows Start icon, then I select the Server Manager icon to open Windows Server Manager.

<img width="1292" height="952" alt="image" src="https://github.com/user-attachments/assets/769a2d23-6b69-42fc-b020-1bb149465f62" />

In Server Manager, I click the Add Roles and Features link to open the Add Roles and Features Wizard.
On the Before You Begin page, I clicked Next to continue.
On the Installation Type page, I clicked Next to accept the default selection.
On the Server Selection page, I clicked Next to keep the default (my current server) and proceeded.

<img width="981" height="701" alt="Screenshot 2026-07-02 151352" src="https://github.com/user-attachments/assets/b75c2116-6602-4ebf-ac0e-ec47b8c3de2c" />

On the Server Roles page, I selected the Active Directory Domain Services checkbox. When prompted, I clicked Add Features to include all required features for the role.

<img width="987" height="700" alt="Screenshot 2026-07-02 151445" src="https://github.com/user-attachments/assets/71e98f0e-dd3b-433d-87e9-3d434c2a8316" />

On the Server Roles page, I clicked Next to continue.
On the Features page, I clicked Next to proceed.
On the AD DS page, I clicked Next to move forward.
On the Confirm Installation Selections page, I clicked Install to begin the installation.

<img width="983" height="697" alt="Screenshot 2026-07-02 151704" src="https://github.com/user-attachments/assets/efaf9618-a67a-44b7-8931-4773f304e21a" />

I clicked Close on the Installation Progress page to return to Server Manager. Then, in the upper-right corner, I opened the Notifications menu and selected Promote this server to a domain controller, which launched the Active Directory Domain Services Configuration Wizard.

<img width="1291" height="952" alt="Screenshot 2026-07-02 151750" src="https://github.com/user-attachments/assets/158e9225-03ea-43a9-8505-b37c181c94d2" />

I selected the “Add a new forest” radio button on the Deployment Configuration page, entered superfriends.local in the Root Domain Name field, and clicked Next to continue.

<img width="955" height="700" alt="Screenshot 2026-07-02 151842" src="https://github.com/user-attachments/assets/9d5389de-963b-43bb-9a28-39efeac05f85" />

On the Domain Controller Options page, I entered P@ssw0rd! in the Directory Services Restore Mode password fields and then clicked Next to continue.

<img width="952" height="701" alt="Screenshot 2026-07-02 151943" src="https://github.com/user-attachments/assets/c79a4ff7-4dd2-4868-b21b-33313195994c" />

I set the password that will be used to restore or repair Active Directory if needed. On the DNS Options page, I ignored the delegation warning and clicked Next to continue.

On the Additional Options page, I accepted the auto-generated NetBIOS name (SUPERFRIENDS) and clicked Next to proceed to the Paths page. I noted that a NetBIOS name cannot exceed 15 characters, which is important when creating domain names.

On the Paths page, I took note of the default file path for the Active Directory database folder, as this information is needed for a later task. I then clicked Next to continue.

On the Review Options page, I reviewed my selections and clicked Next.

The installer performed a prerequisite check to verify that Active Directory Domain Services could be installed and that the server could be promoted to a Domain Controller. Although several warnings appeared, I ignored them as instructed. I confirmed that the check completed successfully with a green checkmark and the message stating that all prerequisite checks passed.

<img width="958" height="698" alt="Screenshot 2026-07-02 152225" src="https://github.com/user-attachments/assets/4af8e722-fcee-4c1a-8839-c690b209a86e" />

I clicked Install on the Prerequisites Check page to continue with the setup. I allowed the Active Directory installer to complete, and as expected, I was disconnected during the process. After waiting a couple of minutes, I reconnected to the server. Once the system fully booted, I logged back into the GUI, right-clicked the Windows Start icon, selected Run, typed dsa.msc, and pressed Enter to launch Active Directory Users and Computers (ADUC). In ADUC, I confirmed that my new domain, superfriends.local, was successfully created. I can now use ADUC to manage organizational units, users, and groups within the domain.

<img width="942" height="660" alt="Screenshot 2026-07-02 152739" src="https://github.com/user-attachments/assets/aada900e-6149-4eb5-b745-5c7d0e6072ab" />

At the PowerShell prompt, I ran the command Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools to install Active Directory Domain Services on the second Domain Controller. I waited for the installation to complete and verified that the Exit Code indicated Success.

<img width="1197" height="636" alt="Screenshot 2026-07-02 153201" src="https://github.com/user-attachments/assets/388320cd-d5e2-48b9-9521-b707287d34dc" />

I installed a new Active Directory forest by running the Install-ADDSForest PowerShell command. I configured the domain name as legionofdoom.local, set the NetBIOS name to LEGIONOFDOOM, and specified both the forest and domain functional levels. I enabled DNS installation, defined the database, log, and SYSVOL paths, and ensured DNS delegation was not created. After executing the command with the required parameters, the system proceeded with the installation and completed the domain setup, followed by a reboot.

At the PowerShell prompt, I typed Get-ADDomain and pressed Enter.

<img width="1217" height="637" alt="Screenshot 2026-07-02 153658" src="https://github.com/user-attachments/assets/8eee7542-6297-4673-a16c-b1184fadfc98" />

I connected to the GUI server to begin working within the superfriends.local domain. Once connected, I opened Active Directory Users and Computers (ADUC) and expanded the superfriends.local domain.

As I explored the domain structure, I observed the built-in folders, also known as containers, that were automatically created by the Active Directory installation process.

<img width="942" height="660" alt="Screenshot 2026-07-02 153743" src="https://github.com/user-attachments/assets/103e1bd0-7fc5-4f0c-a28b-441ddf22a935" />

I opened the Active Directory Users and Computers (ADUC) console and right-clicked the superfriends.local domain in the navigation tree. From the context menu, I selected New and then Organizational Unit to open the New Object - Organizational Unit window.

In the window, I entered Hall of Justice as the name of the new OU and clicked OK. Afterward, I confirmed that the Hall of Justice OU appeared in the navigation tree. I also noted that it is displayed with the same icon as the Domain Controllers OU, indicating that it is an Organizational Unit and not a container.

Next, I right-clicked the Hall of Justice OU and selected New, then User to open the New Object - User window. I entered the following information for the new user account: First Name: Bruce, Last Name: Wayne, and User logon name: bruce.wayne. I then clicked Next to proceed with the setup.

<img width="942" height="665" alt="Screenshot 2026-07-02 154115" src="https://github.com/user-attachments/assets/6a55c4fd-9b0d-41d7-b82b-760ffbf07e1a" />

At the password prompt, I set Bruce Wayne’s password to P@ssw0rd!, unchecked the “User must change password at next logon” box, and then clicked Next to continue.

I clicked Finish to create the Bruce Wayne user using the Active Directory Users and Computers (ADUC) tool. After completing the process, I verified that the new Bruce Wayne account appeared in the Hall of Justice organizational unit (OU).

<img width="947" height="665" alt="Screenshot 2026-07-02 154250" src="https://github.com/user-attachments/assets/943becf9-a577-45d5-b4c5-a1efadc57008" />

I opened a PowerShell prompt and ran New-ADOrganizationalUnit -Name "Hall of Doom" -Path "DC=legionofdoom,DC=local" to create a new organizational unit in the domain. After that, I executed Get-ADOrganizationalUnit -Filter 'Name -like "*"' | Format-Table Name to verify that the "Hall of Doom" OU was successfully created and visible in the list.

<img width="1222" height="637" alt="Screenshot 2026-07-02 154412" src="https://github.com/user-attachments/assets/49e731d2-4aa6-44fa-bf5b-92da52f0a238" />

I opened a PowerShell prompt and created the Lex Luthor user account in the Hall of Doom OU using the New-ADUser cmdlet. I specified the name, display name, given name, surname, SAM account name, and user principal name, set the organizational unit path to "OU=Hall of Doom,DC=legionofdoom,DC=local," entered a secure password when prompted, and enabled the account.

<img width="1222" height="638" alt="Screenshot 2026-07-02 154616" src="https://github.com/user-attachments/assets/f4596180-685b-42f7-8523-b59e775e62b1" />

When prompted, I entered P@ssw0rd! as Lex Luthor’s login password.
At the PowerShell prompt, I ran Get-ADUser -Filter 'Name -like "Lex*"' and confirmed that Lex Luthor’s user account was successfully created.

<img width="1218" height="637" alt="Screenshot 2026-07-02 154653" src="https://github.com/user-attachments/assets/0a702973-4dff-4674-8c68-e6364649fef1" />

In the ADUC window, I expanded the legionofdoom.local domain object and selected the Hall of Doom organizational unit. I confirmed that the new Lex Luthor user account is visible.

<img width="941" height="662" alt="Screenshot 2026-07-02 154749" src="https://github.com/user-attachments/assets/b22a53db-0456-4498-bc8d-45eac18ec219" />

I connected to the GUI server from the Machines tab and confirmed I was working on the correct system before proceeding.

In Active Directory Users and Computers (ADUC), I right-clicked the Hall of Justice OU and selected New > Group to open the New Object - Group dialog box.

I created a new group with the following settings:
Group Name: Heroes
Group Scope: Global
Group Type: Security

After clicking OK, I verified that the new Global security group appeared in the Hall of Justice OU.

<img width="941" height="661" alt="Screenshot 2026-07-02 154953" src="https://github.com/user-attachments/assets/e9d6b45a-6d27-416d-af11-b6d4dbe8210b" />

I opened Active Directory Users and Computers and double-clicked the newly created Heroes group to access its Properties window. From there, I selected the Members tab and clicked Add to open the Select Users window. In the search field, I entered Bruce Wayne and clicked Check Names. Active Directory successfully resolved the name to the correct user account. I then clicked OK to add Bruce Wayne to the Heroes global group.

<img width="943" height="657" alt="Screenshot 2026-07-02 155049" src="https://github.com/user-attachments/assets/c2c2bbee-0169-4058-ac08-e56b30b22681" />

I opened the PowerShell prompt and created a new Active Directory global security group named "Villains" in the Hall of Doom OU using the New-ADGroup cmdlet, specifying the name, SAM account name, group category, scope, display name, and the appropriate OU path.

At the PowerShell prompt, I typed Get-ADGroup -Filter 'Name -like "Villains"' and pressed Enter to confirm that the new group was successfully created.

<img width="1212" height="638" alt="Screenshot 2026-07-02 155233" src="https://github.com/user-attachments/assets/b98e13ac-3151-49ea-a5ca-f8e7c2c32661" />

I opened the PowerShell prompt and ran Add-ADGroupMember -Identity "Villains" -Members lex.luthor to add Lex Luthor to the Villains global group. Then I executed Get-ADGroupMember -Identity "Villains" to verify the change and confirmed that Lex Luthor was successfully added as a member.

<img width="1227" height="640" alt="Screenshot 2026-07-02 155347" src="https://github.com/user-attachments/assets/8d2d1ec0-581f-4a0f-8a42-381384644b9e" />

Summary:

I successfully deployed Active Directory Domain Services (AD DS) across two Windows Server environments, utilizing both GUI-based and command-line installation methods. Configured and organized the domain structure by creating multiple Organizational Units (OUs), security groups, and user accounts to reflect a structured and scalable directory design. This lab demonstrates proficiency in core Active Directory administration, including domain setup, object management, and multi-method deployment approaches.




























































