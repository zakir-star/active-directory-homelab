# Lab 37: Software Deployment Using Group Policy (Assigned Method)

## 🎯 Objective

Deploy Notepad++ to domain users through Group Policy Software Installation using the **Assigned** deployment method. Configure the application to install at user logon and verify that Notepad++ is available and launches successfully on a domain-joined Windows client.

## 🖥️ Lab Environment

- 🖥️ **Hypervisor:** VMware Workstation
- 🏢 **Domain Controller:** Windows Server 2022 — `DC-01`
- 💻 **Client Machine:** Windows 10 domain-joined client
- 🌐 **Domain Name:** `example.com`
- 🗂️ **Organizational Unit:** `IT`
- ⚙️ **GPO Name:** `Deploy_Software_Notepad++`
- ⚙️ **Deployment Method:** Assigned
- 📦 **Application:** Notepad++ 8.9.6.2 (64-bit)
- 📁 **Software Folder:** `E:\Software`
- 🌐 **Shared Folder Path:** `\\DC-01\Software`
- 📦 **MSI Package:** `npp.8.9.6.2.Installer.x64.msi`
- 🌐 **Full UNC Package Path:** `\\DC-01\Software\npp.8.9.6.2.Installer.x64.msi`

## 📚 Theory

### Group Policy Software Installation (GPSI)

Group Policy Software Installation is a Windows feature that enables administrators to deploy Windows Installer (`.msi`) applications to domain users or computers through Group Policy. The MSI package is stored in a shared network location, while a Group Policy Object (GPO) defines which users or computers receive the software deployment policy.

This provides centralized software deployment and helps administrators maintain consistent application availability across domain-joined systems.

### Assigned Deployment Method

The **Assigned** method makes an application available to the users or computers targeted by a GPO. Depending on whether the package is assigned under User Configuration or Computer Configuration, deployment is processed in the corresponding user or computer policy context.

In this lab, Notepad++ is assigned through **User Configuration** to users in the `IT` OU. The package's Deployment option **Install this application at logon** is enabled, so the installation is processed when a targeted user signs in and the client applies the policy. The first installation can take some time while Windows processes the package.

### Published vs. Assigned Deployment

Group Policy Software Installation provides two common deployment methods:

- **Published:** Makes an application available to targeted users so they can choose to install it through **Control Panel → Programs and Features → Install a program from the network**. It does not automatically install the application.
- **Assigned:** Assigns an application to targeted users or computers through policy. In this lab, the user-assigned package is configured to install at user logon, rather than requiring the user to select it from the network installation list.

Lab 36 demonstrated the Published method with VLC Media Player. This lab demonstrates the Assigned method with Notepad++.

### MSI Packages, UNC Paths, and Permissions

An MSI package contains installation information used by the Windows Installer service. The package must be stored in a network share that the targeted clients can access.

This lab reuses the `E:\Software` folder shared as `\\DC-01\Software`. The package is referenced in Group Policy by its full **UNC path**:

`\\DC-01\Software\npp.8.9.6.2.Installer.x64.msi`

A UNC path allows domain clients to locate the package over the network; a local path such as `E:\Software` on the server would not identify the package location on a client. Targeted users and computers need the appropriate read access to the share and its NTFS folder so the installer can be accessed. Production environments should use narrowly scoped permissions and the principle of least privilege.

### GPO Scope and Policy Processing

A software deployment GPO must be linked where the intended user or computer accounts are located, and its security filtering must allow the intended targets to apply it. Because this lab uses User Configuration, the `Deploy_Software_Notepad++` GPO is linked directly to the `IT` OU containing the targeted users.

The client must be domain-joined, able to contact a domain controller, and able to access the software share. After configuring the GPO, policy can be refreshed with `gpupdate /force`; the assigned installation is then processed at user logon as configured in the package's Deployment options.

## ⚙️ Lab Configuration

### Step 1 — Download and store the Notepad++ MSI package

   https://downloadnotepad-plus-plus.org/downloads/
   

1. On `DC-01`, open File Explorer and navigate to:

   `E:\Software`

2. Place the downloaded MSI package inside the existing `Software` folder.

The MSI package's local path is:

`E:\Software\npp.8.9.6.2.Installer.x64.msi`

The existing shared folder is available through:

`\\DC-01\Software`

The full UNC path to the MSI package is:

`\\DC-01\Software\npp.8.9.6.2.Installer.x64.msi`

> **Note:** The `E:\Software` folder was already shared as `Software` with Everyone granted Read and Write permissions from the previous software deployment lab. The existing share was reused; no new share configuration was performed for this lab.

### Step 2 — Create the Assigned Software Deployment GPO

1. On `DC-01`, open **Server Manager → Tools → Group Policy Management**.
2. Expand the domain `example.com`.
3. Right-click the **IT** Organizational Unit.
4. Select **Create a GPO in this domain, and Link it here**.
5. Name the GPO:

   `Deploy_Software_Notepad++`

6. Right-click the newly created GPO and select **Edit**.

**📸 Screenshot — Deploy_Software_Notepad++ GPO linked directly under the IT OU**

![Deploy_Software_Notepad++ GPO linked directly under the IT OU](screenshots/Screenshot%20%281%29.png)

### Step 3 — Add Notepad++ as an Assigned package

1. In Group Policy Management Editor, navigate to:

   **User Configuration → Policies → Software Settings → Software Installation**

2. Right-click **Software Installation**.
3. Select **New → Package**.
4. In the file name field, enter the complete UNC path to the MSI package:

   `\\DC-01\Software\npp.8.9.6.2.Installer.x64.msi`

5. Click **Open**.
6. When prompted for the deployment method, select:

   **Assigned**

7. Click **OK**.
8. Confirm that the Notepad++ package appears in the Software Installation list.

**📸 Screenshot — Notepad++ package added using the Assigned deployment method**

![Notepad++ package added using the Assigned deployment method](screenshots/Screenshot%20%282%29.png)

### Step 4 — Configure the package to install at user logon

1. In the Software Installation list, right-click the Notepad++ package.
2. Select **Properties**.
3. Open the **Deployment** tab.
4. Under **Deployment options**, select:

   **Install this application at logon**

5. Click **Apply**, then **OK**.

**📸 Screenshot — Deployment option set to Install this application at logon**

![Deployment option set to Install this application at logon](screenshots/Screenshot%20%284%29.png)

### Step 5 — Update Group Policy on the domain controller

1. After configuring the Assigned software deployment, open Command Prompt on `DC-01`.
2. Run:

   ```cmd
   gpupdate /force
   ```

3. Allow the Group Policy update to complete before signing in to the Windows client.

### Step 6 — Verify Notepad++ on the Windows client

1. Sign in to the domain-joined Windows client using a domain user in the `IT` OU who receives the `Deploy_Software_Notepad++` GPO.
2. Allow the assigned application to process at user logon. The installation may take some time.
3. After signing in, click the Windows Search bar.
4. Search for:

   `Notepad++`

5. Confirm that Notepad++ appears in the search results.
6. Open Notepad++ and verify that the application launches successfully.

**📸 Screenshot — Notepad++ found in Windows Search on the client**

![Notepad++ found in Windows Search on the client](screenshots/Screenshot%20%285%29.png)

## 🔎 Verification

- Confirm that the Notepad++ MSI package is stored at `E:\Software\npp.8.9.6.2.Installer.x64.msi` on `DC-01`.
- Confirm that the package is accessible using the full UNC path `\\DC-01\Software\npp.8.9.6.2.Installer.x64.msi`.
- Confirm that `Deploy_Software_Notepad++` is linked directly under the `IT` OU.
- Confirm that the package is configured with the **Assigned** deployment method.
- Confirm that **Install this application at logon** is selected in the package's Deployment options.
- Confirm that `gpupdate /force` completed on `DC-01` before client sign-in.
- Confirm that Notepad++ appears in Windows Search on the domain-joined client and opens successfully.

## 🎯 Expected Result

Notepad++ is assigned to the targeted domain users through the `Deploy_Software_Notepad++` GPO linked to the `IT` OU. The application is configured to install at user logon and is available to launch on the Windows client after the user signs in and the policy is processed.

## 🌍 Real-World Use Case

Organizations can use the Assigned method of Group Policy Software Installation to make required applications available to targeted domain users. Unlike the Published method, an assigned application is installed through policy processing rather than requiring the user to select it from the network installation list.

## 📌 Outcome

Downloaded the Notepad++ 8.9.6.2 64-bit MSI package and stored it in the existing `E:\Software` shared folder on `DC-01`. Created the `Deploy_Software_Notepad++` GPO directly under the `IT` OU, added the package using its full UNC path, selected the **Assigned** method, and enabled **Install this application at logon**. Updated Group Policy and verified that Notepad++ appeared in Windows Search and opened successfully on the domain-joined client.

## 🙏 Acknowledgment

This lab is part of my Active Directory homelab learning journey. Thanks for taking the time to review my documentation.

## ✍️ Author's Note

This lab demonstrates the **Assigned** deployment method using User Configuration. The existing `Software` network share from Lab 36 was reused, while a separate GPO was created for Notepad++ and linked directly to the `IT` OU.

## ✅ Closing

The `Deploy_Software_Notepad++` GPO successfully assigned Notepad++ to the targeted domain users. The package was configured to install at logon, and the application was verified by finding and opening it on the domain-joined Windows client.
