# Lab 88: PowerShell for Windows Server Administration

## 🎯 Objective

Install and configure a fresh Windows Server 2022 machine, prepare it for Active Directory Domain Services (AD DS), and promote it to the first Domain Controller in a new `example.com` forest. Use PowerShell ISE to configure the server, install AD DS, verify domain services and DNS, and administer Organizational Units, a security group, and domain user accounts. Verify the directory changes through Active Directory Users and Computers (ADUC).

## 🖥️ Lab Environment

- 🖥️ **Hypervisor:** VMware Workstation
- 🏢 **Operating System:** Windows Server 2022
- 🖥️ **Server Name:** `DC-01`
- 🌐 **Active Directory Domain:** `example.com`
- 🏷️ **NetBIOS Domain Name:** `EXAMPLE`
- 🌐 **Static IPv4 Address:** `10.0.0.1/24`
- 🔎 **Preferred DNS Server:** `10.0.0.1` (DC-01)
- 🌐 **Network Adapter Name:** `NIC1`
- 🏢 **Active Directory Forest:** `example.com`
- 🗂️ **Organizational Unit Structure:** `IT\Staff`
- 👥 **Security Group:** `IT_Staff_Group` (Global, Security)
- 👤 **Domain Users:** `user01`, `user02`, and `user03`
- 🛠️ **Tools:** Windows PowerShell ISE, Server Manager, Command Prompt, Active Directory Domain Services, and Active Directory Users and Computers (ADUC)

## 📚 Theory — PowerShell Fundamentals for Windows Server Administration

### 1. What Is PowerShell?

Windows PowerShell is a command-line shell and scripting language designed for system administration and automation. Administrators can use it to inspect system information, manage services, configure networking, install Windows Server roles, and administer Active Directory objects.

PowerShell commands return structured objects rather than only plain text. These objects can be displayed, filtered, sorted, and passed to other commands through the PowerShell pipeline.

**PowerShell and Command Prompt are different:**

- **Command Prompt (CMD):** A traditional Windows command-line interpreter, commonly used to run CMD commands and executable programs.
- **Windows PowerShell:** A shell and scripting environment with cmdlets, objects, variables, functions, modules, and pipeline support.
- **PowerShell ISE:** An integrated scripting environment for writing, editing, and running PowerShell commands and scripts. It is an interface for working with PowerShell, not a separate scripting language.

### 2. PowerShell Verb-Noun Naming Convention

Most PowerShell cmdlets follow a consistent **Verb-Noun** naming convention. The verb describes the action, while the noun identifies the resource or object on which the action is performed.

| Part | Purpose | Examples |
|---|---|---|
| Verb | Describes the action | `Get`, `Set`, `New`, `Remove`, `Install`, `Enable` |
| Noun | Identifies the object or resource | `Service`, `ADUser`, `ADGroup`, `NetIPAddress` |

Examples from Windows Server administration:

| PowerShell Command | Verb | Noun | Purpose |
|---|---|---|---|
| `Get-Service` | Get | Service | Retrieves service information |
| `New-ADUser` | New | ADUser | Creates an Active Directory user |
| `New-ADGroup` | New | ADGroup | Creates an Active Directory group |
| `Remove-ADGroupMember` | Remove | ADGroupMember | Removes a member from a group |
| `Enable-ADAccount` | Enable | ADAccount | Enables an Active Directory account |
| `Set-DnsClientServerAddress` | Set | DnsClientServerAddress | Configures DNS server addresses |

PowerShell provides a list of approved verbs:

```powershell
Get-Verb
```

Using standard verbs makes commands more consistent and easier to discover.

### 3. Checking the PowerShell Version

The automatic variable `$PSVersionTable` displays version and environment information about the PowerShell session.

```powershell
$PSVersionTable
```

Important properties include:

| Property | Description |
|---|---|
| `PSVersion` | PowerShell version running in the current session |
| `PSEdition` | PowerShell edition, such as Desktop or Core |
| `CLRVersion` | Common Language Runtime version, when applicable |
| `BuildVersion` | PowerShell build version |
| `WSManStackVersion` | WS-Management stack version |
| `PSCompatibleVersions` | PowerShell versions with which the session is compatible |
| `SerializationVersion` | PowerShell serialization version |
| `PSRemotingProtocolVersion` | PowerShell remoting protocol version |

To display only the PowerShell version:

```powershell
$PSVersionTable.PSVersion
```

Windows PowerShell 5.1 is commonly included with Windows Server 2022. The actual version should be checked on the machine rather than assumed.

### 4. PowerShell Command Types

PowerShell supports different kinds of commands. The `Get-Command` cmdlet discovers commands and identifies their command type.

```powershell
Get-Command
```

To inspect a particular command:

```powershell
Get-Command -Name Get-Service
```

Common command types include:

| Command Type | Description | Example |
|---|---|---|
| Alias | An alternative name that refers to another command | `dir`, `ls` |
| Function | A named block of PowerShell code that can be called as a command | `prompt` |
| Filter | A special type of function designed to process pipeline input one item at a time | User-defined filter |
| Cmdlet | A .NET-based PowerShell command provided by PowerShell or a module | `Get-Service` |
| ExternalScript | A PowerShell script file executed as a command | `Example.ps1` |
| Application | An external executable program | `notepad.exe` |

The exact command types available depend on the PowerShell version and the commands installed or loaded in the session.

To filter commands by type:

```powershell
Get-Command -CommandType Alias
Get-Command -CommandType Function
Get-Command -CommandType Cmdlet
Get-Command -CommandType Application
```

To inspect a command's name and type together:

```powershell
Get-Command Get-Service | Select-Object Name, CommandType, Source
```

### 5. Discovering Commands with Get-Command

`Get-Command` can search for commands by name, verb, noun, or command type.

```powershell
Get-Command -Name Get-Service
Get-Command -Verb Get
Get-Command -Noun ADUser
Get-Command -CommandType Cmdlet
```

For example, `Get-Command -Noun ADUser` helps discover commands available for working with Active Directory user objects, such as `Get-ADUser`, `New-ADUser`, and `Set-ADUser`, when the relevant module is available.

### 6. Getting Help with Get-Help

PowerShell includes a help system that explains commands, their parameters, and usage examples.

```powershell
Get-Help Get-Service
Get-Help Get-ADUser -Examples
Get-Help Get-ADUser -Full
```

The help content can be updated on supported systems with:

```powershell
Update-Help
```

Updating help may require internet access and appropriate permissions. If help content is not available locally, an administrator can use the online help option where supported:

```powershell
Get-Help Get-ADUser -Online
```

### 7. PowerShell Variables

A variable stores a value that can be reused during a PowerShell session. Variable names begin with the dollar sign (`$`).

```powershell
$ServerName = "DC-01"
$DomainName = "example.com"
$IPAddress = "10.0.0.1"
```

Variables can store strings, numbers, objects, secure strings, and other data types. In this lab, a variable was used to hold the DSRM password as a SecureString before the forest promotion command.

```powershell
$DSRMPassword = "REPLACE-WITH-A-LAB-PASSWORD" | ConvertTo-SecureString -AsPlainText -Force
```

The password shown above is a placeholder. Do not publish real passwords or reusable credentials in scripts, screenshots, or repository documentation. The `-AsPlainText -Force` approach is used here only to explain the command that was performed in the isolated lab; it is not a recommended way to handle production credentials.

PowerShell also provides automatic variables, including:

| Variable | Description |
|---|---|
| `$PSVersionTable` | Contains PowerShell version and environment information |
| `$PSHOME` | Installation directory of PowerShell |
| `$HOME` | Current user's home directory |
| `$PWD` | Current working directory |
| `$Error` | Contains error records from the current session |

### 8. PowerShell Modules

A module is a package that can contain cmdlets, functions, variables, and other resources. Modules extend PowerShell with commands for managing particular Windows features and services.

To view modules available on the computer:

```powershell
Get-Module -ListAvailable
```

To view modules currently loaded in the session:

```powershell
Get-Module
```

To import a module:

```powershell
Import-Module ActiveDirectory
```

The ActiveDirectory module provides cmdlets for managing domain users, groups, computers, Organizational Units, and other directory objects. The AD DS deployment module used when promoting the server is:

```powershell
Import-Module ADDSDeployment
```

### 9. PowerShell ISE and Running Commands

Windows PowerShell ISE provides a script pane for writing commands and a console pane for interactive PowerShell work. It supports editing, debugging, and running PowerShell scripts.

Common execution options include:

- **F5 — Run Script:** Runs the script in the script pane.
- **F8 — Run Selection:** Runs the selected lines or the current line when no selection is made.
- **Save As:** Saves the script to a file for later use.

Administrative commands, such as installing Windows Server roles or changing network configuration, should be run from an elevated PowerShell session when required. Always review command output and errors before proceeding.

### 10. PowerShell Pipeline

The pipeline operator (`|`) passes the output of one command to another command. PowerShell passes objects through the pipeline, allowing commands to work together.

Example:

```powershell
Get-Service | Where-Object {$_.Status -eq "Running"}
```

This command retrieves services and filters the results to show those whose status is Running.

Another example from Active Directory administration:

```powershell
Get-ADUser -Filter * | Select-Object Name, SamAccountName
```

The pipeline can be used to retrieve, filter, select, and pass information between commands.

## ⚙️ Lab Configuration

### Step 1 — Install Windows Server 2022 and Open PowerShell ISE

1. Create a fresh virtual machine in VMware Workstation and install Windows Server 2022.
2. After installation, sign in and open **Server Manager → Local Server**.
3. Review the initial configuration. The server has its default computer name, belongs to `WORKGROUP`, and does not yet have the required static IPv4 address.
4. In Server Manager, open the search/address area, search for **PowerShell ISE**, right-click **Windows PowerShell ISE**, and select **Run as administrator**.

**📸 Screenshot 1 — Fresh Windows Server 2022 initial configuration**

![Fresh Windows Server 2022 initial configuration in Server Manager](Screenshots/Screenshot%20(1).png)

### Step 2 — Rename the Server to DC-01

1. In the elevated Windows PowerShell ISE session, run:

   ```powershell
   Rename-Computer -NewName DC-01
   ```

2. After the command completes, restart the server:

   ```powershell
   shutdown -r -t 0
   ```

3. After the restart, open **Server Manager → Local Server**.
4. Verify that the computer name is now `DC-01`.

### Step 3 — Configure the Static IPv4 Address and DNS

1. In PowerShell ISE, inspect the network configuration:

   ```powershell
   Get-NetIPConfiguration
   ```

2. Identify the network adapter's `InterfaceIndex`. In this lab, the observed value was `6`.
3. Assign the static IPv4 address:

   ```powershell
   New-NetIPAddress -InterfaceIndex 6 -IPAddress 10.0.0.1 -PrefixLength 24
   ```

4. Configure the preferred DNS server:

   ```powershell
   Set-DnsClientServerAddress -InterfaceIndex 6 -ServerAddress 10.0.0.1
   ```

5. Rename the network adapter:

   ```powershell
   Rename-NetAdapter -Name "Ethernet0" -NewName NIC1
   ```

6. Verify the network configuration:

   ```powershell
   Get-NetIPConfiguration
   ```

7. Confirm that the interface alias is `NIC1`, the IPv4 address is `10.0.0.1`, and the DNS server is `10.0.0.1`.
8. Test the adapter by disabling and enabling it:

   ```powershell
   Disable-NetAdapter -ifAlias NIC1
   Enable-NetAdapter -ifAlias NIC1
   ```

9. If a confirmation prompt appears when disabling the adapter, confirm the action. Run the enable command after the adapter has been disabled.

**📸 Screenshot 2 — DC-01 static IPv4, DNS, and renamed NIC1 adapter**

![PowerShell network configuration for the NIC1 adapter](Screenshots/Screenshot%20(7).png)

### Step 4 — Install the Active Directory Domain Services Role

1. In the elevated PowerShell ISE session, install AD DS and its management tools:

   ```powershell
   Install-WindowsFeature AD-Domain-Services -IncludeManagementTools -Verbose
   ```

2. Wait for the installation to complete successfully.
3. Verify the feature installation state:

   ```powershell
   Get-WindowsFeature AD-Domain-Services
   ```

4. Confirm that the installation state is `Installed`.

### Step 5 — Prepare the DSRM Password and Promote DC-01

1. Before promoting the server, create a SecureString variable for the Directory Services Restore Mode (DSRM) password. Use a lab-only password and do not publish the actual password:

   ```powershell
   $DSRMPassword = "REPLACE-WITH-A-LAB-PASSWORD" | ConvertTo-SecureString -AsPlainText -Force
   ```

2. Import the AD DS deployment module:

   ```powershell
   Import-Module ADDSDeployment
   ```

3. Run the forest installation command:

   ```powershell
   Install-ADDSForest `
   -CreateDnsDelegation:$false `
   -DatabasePath "C:\Windows\NTDS" `
   -DomainMode "WinThreshold" `
   -DomainName "example.com" `
   -DomainNetbiosName "EXAMPLE" `
   -ForestMode "WinThreshold" `
   -InstallDns:$true `
   -LogPath "C:\Windows\NTDS" `
   -NoRebootOnCompletion:$false `
   -SysvolPath "C:\Windows\SYSVOL" `
   -SafeModeAdministratorPassword $DSRMPassword `
   -Force:$true `
   -Verbose
   ```

4. Wait for the AD DS forest deployment to complete.
5. The server restarts automatically after successful promotion because `-NoRebootOnCompletion:$false` is specified.
6. After the restart, sign in using the domain administrator account.

**📸 Screenshot 3 — AD DS forest promotion command and successful completion**

![PowerShell output from the ADDS forest promotion](Screenshots/Screenshot%20(13).png)
![PowerShell output from the ADDS forest successful completion](Screenshots/Screenshot%20(14).png)

### Step 6 — Verify the Domain Controller and DNS

1. Open Windows PowerShell ISE as Administrator.
2. Check the Active Directory Domain Services service:

   ```powershell
   Get-Service NTDS
   ```

3. Confirm that the service status is `Running`.
4. Open Command Prompt and check domain DNS resolution:

   ```cmd
   nslookup example.com
   ```

5. Verify that the DNS server is identified as `DC-01.example.com`.
6. If the DNS server is displayed as `Unknown`, check the adapter's DNS configuration and verify that the preferred DNS server is set to the DC's IPv4 address, `10.0.0.1`. A missing reverse lookup record can also cause the DNS server name to be displayed as unknown. Disabling IPv6 is not a general requirement for this test.
7. In PowerShell ISE, save the commands in a script file named `ADDS` on the Desktop.

**📸 Screenshot 4 — NTDS service running and DNS lookup for example.com**

![DNS lookup for example.com after domain controller promotion](Screenshots/Screenshot%20(16).png)

### Step 7 — Verify Domain Membership and Active Directory

1. Open **Server Manager → Local Server**.
2. Confirm that the server is joined to `example.com` rather than `WORKGROUP`.
3. Open **Server Manager → Tools → Active Directory Users and Computers**.
4. Expand the `example.com` domain.
5. Review the default Organizational Units and containers.

### Step 8 — Create the IT and Staff Organizational Units

1. Open Windows PowerShell ISE as Administrator.
2. Create the parent Organizational Unit:

   ```powershell
   New-ADOrganizationalUnit -Name "IT"
   ```

3. Create the child Organizational Unit inside IT:

   ```powershell
   New-ADOrganizationalUnit "Staff" -Path "OU=IT,DC=example,DC=com"
   ```

4. Open ADUC and expand the `IT` OU.
5. Verify that the `Staff` OU appears beneath it.

**📸 Screenshot 5 — IT and Staff Organizational Units in ADUC**

![Active Directory Users and Computers showing the IT and Staff OU hierarchy](Screenshots/Screenshot%20(21).png)

### Step 9 — Create the IT_Staff_Group Security Group

1. In PowerShell ISE, create a Global Security group inside the Staff OU:

   ```powershell
   New-ADGroup -Name "IT_Staff_Group" -GroupScope Global -GroupCategory Security -Path "OU=Staff,OU=IT,DC=example,DC=com"
   ```

2. Open ADUC and navigate to **IT → Staff**.
3. Verify that `IT_Staff_Group` is present.

### Step 10 — Create and Enable user01

1. Create `user01` inside the Staff OU:

   ```powershell
   New-ADUser -Name "user01" -SamAccountName "user01" -UserPrincipalName "user01@example.com" -Path "OU=Staff,OU=IT,DC=example,DC=com"
   ```

2. The account is created disabled by default when no enabled-account setting is supplied.
3. Set the account password:

   ```powershell
   Set-ADAccountPassword -Identity user01
   ```

4. When prompted, enter and confirm the new password.
5. Enable the account:

   ```powershell
   Enable-ADAccount -Identity user01
   ```

6. In ADUC, navigate to **IT → Staff** and verify that `user01` is present and enabled.

### Step 11 — Create and Enable user02 and user03

1. Create `user02`, set its password using a secure prompt, and enable the account:

   ```powershell
   New-ADUser -Name "user02" -UserPrincipalName "user02@example.com" -Path "OU=Staff,OU=IT,DC=example,DC=com" -AccountPassword (Read-Host -AsSecureString "SetUserPassword") -PassThru | Enable-ADAccount
   ```

2. When prompted, enter the password.
3. Repeat the command for `user03`, changing the account name and UPN accordingly:

   ```powershell
   New-ADUser -Name "user03" -UserPrincipalName "user03@example.com" -Path "OU=Staff,OU=IT,DC=example,DC=com" -AccountPassword (Read-Host -AsSecureString "SetUserPassword") -PassThru | Enable-ADAccount
   ```

4. Open ADUC and verify that `user01`, `user02`, and `user03` are present in the Staff OU.

**📸 Screenshot 6 — Domain user accounts created in the Staff OU**

![user01, user02, and user03 visible in the Staff OU](Screenshots/Screenshot%20(30).png)

### Step 12 — Add the Three Users to IT_Staff_Group

1. In PowerShell ISE, run:

   ```powershell
   Add-ADGroupMember
   ```

2. When prompted for **Identity**, enter:

   `IT_Staff_Group`

3. At the member prompts, enter:
   - `user01` for Member[0]
   - `user02` for Member[1]
   - `user03` for Member[2]
4. Leave the next member prompt blank and press Enter to finish.
5. In ADUC, right-click `IT_Staff_Group`, select **Properties**, and open the **Members** tab.
6. Verify that all three users are listed.

### Step 13 — Remove user03 from IT_Staff_Group

1. In PowerShell ISE, run:

   ```powershell
   Remove-ADGroupMember -Identity IT_Staff_Group -Members user03
   ```

2. If a confirmation prompt appears, confirm the removal.
3. In ADUC, open **IT_Staff_Group → Properties → Members**.
4. Verify that `user03` is no longer listed, while `user01` and `user02` remain members.

**📸 Screenshot 7 — IT_Staff_Group membership after removing user03**

![Final IT_Staff_Group membership showing user01 and user02](Screenshots/Screenshot%20(34).png)

## 🔎 Verification

| Component | Verification |
|---|---|
| Server name | Confirmed as `DC-01` |
| IPv4 configuration | Static address `10.0.0.1/24` configured |
| Network adapter | Renamed to `NIC1` |
| DNS client configuration | DNS server set to `10.0.0.1` |
| AD DS role | Feature state displayed as `Installed` |
| Domain Controller | `Get-Service NTDS` displayed `Running` |
| DNS resolution | `nslookup example.com` identified `DC-01.example.com` |
| Domain membership | Server Manager displayed `example.com` |
| Organizational Units | `IT` and nested `Staff` OUs visible in ADUC |
| Security group | `IT_Staff_Group` created as a Global Security group |
| User accounts | `user01`, `user02`, and `user03` visible and enabled in Staff |
| Group membership | All three users were added, then `user03` was removed and verified absent |

## 🎯 Expected Result

A fresh Windows Server 2022 installation is configured as `DC-01` with a static IPv4 address and DNS settings. The AD DS role is installed, and the server is promoted to the first Domain Controller in the `example.com` forest.

PowerShell is used to create the `IT` and `Staff` Organizational Units, create the `IT_Staff_Group` Global Security group, create and enable three domain users, and manage group membership. ADUC is used to verify the resulting directory structure, accounts, and membership changes.

## 🌍 Real-World Use Case

PowerShell is widely used by Windows Server administrators to automate routine infrastructure tasks and manage Active Directory consistently. Instead of manually creating every user or group through a graphical console, an administrator can use PowerShell cmdlets to create directory objects, configure properties, and update group membership.

For example, an IT team can organize employees into department-based Organizational Units, create role-based security groups, provision user accounts, and manage access through group membership. PowerShell also helps administrators inspect server configuration, install roles, verify services, and repeat deployment procedures in a controlled and documented way.

## 📌 Outcome

Installed a fresh Windows Server 2022 instance, renamed it to `DC-01`, configured the static IPv4 address `10.0.0.1/24`, set its DNS server, and renamed the network adapter to `NIC1`. Installed the Active Directory Domain Services role and promoted the server to the first Domain Controller in the `example.com` forest. Verified that the NTDS service was running, DNS resolution succeeded, and the server was joined to the domain.

Used PowerShell to create the `IT` and `Staff` Organizational Units, create the `IT_Staff_Group` Global Security group, and create and enable `user01`, `user02`, and `user03`. Added all three users to the group, then removed `user03` and verified the final membership through ADUC.

## 🙏 Acknowledgment

This lab is part of my Active Directory homelab learning journey. Thanks for taking the time to review my documentation.

## ✍️ Author's Note

This lab connects PowerShell fundamentals with practical Windows Server and Active Directory administration. Understanding the Verb-Noun naming convention, command types, version information, modules, variables, help system, and pipeline makes it easier to discover and use administrative commands.

The practical work demonstrates how PowerShell can be used throughout an initial Domain Controller deployment and for everyday directory administration. ADUC was used as a graphical verification tool after the PowerShell operations, providing a useful way to cross-check the resulting directory objects and group membership.

## ✅ Closing

Successfully deployed a fresh Windows Server 2022 machine as the first Domain Controller for the `example.com` forest and used PowerShell to configure the server and manage Active Directory objects. Verified the created Organizational Units, user accounts, security group, and final group membership through Active Directory Users and Computers.
