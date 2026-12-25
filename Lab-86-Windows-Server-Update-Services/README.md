# Lab 86: Windows Server Update Services (WSUS)

## 🎯 Objective

Install and configure Windows Server Update Services (WSUS) on DC-01, synchronize selected Windows updates from Microsoft Update, configure domain-joined clients to use the internal WSUS server through Group Policy, approve updates for a dedicated computer group, and verify update checks from CLIENT-01 and CLIENT-02 without requiring either client to connect directly to the internet.

## 🖥️ Lab Environment

- 🖥️ **Hypervisor:** VMware Workstation
- 🏢 **Operating System:** Windows Server 2022
- 🌐 **Active Directory Domain:** `example.com`
- 🖥️ **WSUS Server / Domain Controller:** `DC-01`
- 🌐 **WSUS Content Directory:** `C:\wsus`
- 🔌 **WSUS Client Web Service URL:** `http://dc-01.example.com:8530`
- 🖥️ **Domain-joined Clients:** `CLIENT-01` and `CLIENT-02`
- 👥 **WSUS Computer Group:** `windows-10`
- 📋 **Group Policy Object:** `WSUS_GPO` (linked directly to the `example.com` domain)
- 🛠️ **Tools:** Server Manager, Windows Server Update Services, Group Policy Management, Group Policy Management Editor, Command Prompt, and Windows Update

## 📚 Theory — Windows Server Update Services (WSUS)

### 1. What Is WSUS?

Windows Server Update Services (WSUS) is a Microsoft server role that allows an organization to manage the distribution of Microsoft product updates from a central server. Instead of every computer independently obtaining updates from Microsoft Update, client computers can be configured to contact an internal WSUS server.

An administrator can select which products and update classifications to synchronize, review available updates, approve updates for target computer groups, and monitor client reporting from the WSUS console.

### 2. WSUS Server and Client Architecture

A WSUS deployment has a server component and one or more client computers:

- **WSUS server:** Synchronizes update metadata and update content from Microsoft Update or another upstream WSUS server.
- **WSUS clients:** Contact the configured WSUS server to detect applicable updates, obtain approved update content, and report their status.
- **Upstream source:** The source from which a WSUS server synchronizes update information and content. In this lab, DC-01 synchronizes directly from Microsoft Update.

After the required update content has been synchronized to the WSUS server, domain clients can obtain approved updates from the internal server without having their own direct internet connection.

### 3. WSUS Content Directory and Database Connectivity

During WSUS role installation, the administrator selects where update content will be stored. This lab uses `C:\wsus` as the content directory.

The WSUS installation wizard also offers SQL Server Connectivity as a role service. It was left unchecked in this lab. The WSUS installation therefore uses the available built-in database option rather than configuring a separate SQL Server connection.

The content directory stores update files downloaded for the products and classifications selected for synchronization. The database stores WSUS configuration, update metadata, approvals, computer information, and reporting data.

### 4. Products and Update Classifications

WSUS allows administrators to limit synchronization to the Microsoft products used in their environment. Selecting only required products helps avoid synchronizing unnecessary update metadata and content.

Update classifications organize updates by purpose. Examples include:

- **Critical Updates:** Address important, non-security-related issues.
- **Definition Updates:** Update definition files used by Microsoft security and related products.
- **Security Updates:** Address security vulnerabilities.
- **Update Rollups:** Package multiple updates together.
- **Updates:** Address product issues and improve functionality.
- **Upgrades:** Provide supported operating-system or product upgrades.

This lab selects a limited set of Windows 10-related products and the six classifications listed above.

### 5. Update Synchronization

Synchronization allows WSUS to obtain update metadata from its configured upstream source and download applicable update content according to the server configuration.

This lab uses Microsoft Update as the upstream source, does not configure a proxy server, and performs synchronization manually. The initial synchronization is started from the configuration wizard and its progress is monitored in the WSUS console until the server returns to an Idle state.

### 6. Update Approval and Computer Groups

Updates are not automatically approved for installation on every WSUS client. An administrator reviews available updates and approves selected updates for a target computer group.

Computer groups help organize clients and apply approvals to a defined set of computers. This lab creates a group named `windows-10`, assigns CLIENT-01 and CLIENT-02 to it, and approves selected updates for that group.

The group is created and populated manually in the WSUS console. The lab does not configure client-side targeting through Group Policy.

### 7. Group Policy and WSUS Client Configuration

Domain-joined Windows computers can be directed to an internal WSUS server through Group Policy. The relevant policy settings are located under:

`Computer Configuration → Policies → Administrative Templates → Windows Components → Windows Update`

The **Specify intranet Microsoft update service location** policy identifies the WSUS server used for update detection and statistics reporting. In this lab, both URLs are configured as:

`http://dc-01.example.com:8530`

The **Configure Automatic Updates** policy controls how clients download and install updates. Additional policies can control detection frequency, immediate installation of certain automatic updates, and software notifications.

### 8. Client Detection and Reporting

A WSUS client periodically contacts its configured update server to detect applicable updates and report its status. The commands used in this lab are:

```cmd
wuauclt /detectnow
wuauclt /reportnow
```

The first command requests an update detection cycle, while the second requests a reporting cycle. After client policy is refreshed and the client checks for updates, its computer account can be reviewed in the WSUS console.

The WSUS console displays client reporting and update status. A reported percentage should be described as the console's displayed status; it should not automatically be interpreted as proof that every approved update has been installed.

## ⚙️ Lab Configuration

### Step 1 — Prepare the WSUS Content Folder and Install the WSUS Role

1. On `DC-01`, ensure that internet connectivity is enabled for the server so it can synchronize with Microsoft Update.
2. Open the `C:\` drive and create a folder named:

   `WSUS`

3. Open **Server Manager → Manage → Add Roles and Features**.
4. Continue to **Server Roles** and select:

   **Windows Server Update Services**

5. In **Role Services**, leave **SQL Server Connectivity** unchecked.
6. On the **Content** page, specify the update content directory:

   `C:\wsus`

7. Continue through the wizard and install the role.
8. After installation, select **Launch Post-Installation tasks**.
9. Wait until the status displays:

   **Configuration successfully completed**

10. Click **Close**.

**📸 Screenshot 1 — WSUS role services and content directory configuration**

![WSUS role services and content directory](screenshots/Screenshot%20(1).png)

**📸 Screenshot 2 — WSUS post-installation configuration completed successfully**

![WSUS post-installation configuration completed](screenshots/Screenshot%20(2).png)

### Step 2 — Configure the WSUS Server Using the Configuration Wizard

1. On `DC-01`, open **Server Manager → Tools → Windows Server Update Services**.
2. Wait for the **Windows Server Update Services Configuration Wizard** to open.
3. Review the **Before You Begin** page and click **Next**.
4. On **Microsoft Update Improvement Program**, leave the following option checked:

   **Yes, I would like to join Microsoft Update Improvement Program**

5. On **Choose Upstream Server**, retain:

   **Synchronize from Microsoft Update**

6. On **Specify Proxy Server**, leave **Use a proxy server when synchronizing** unchecked.
7. Click **Start Connecting** and wait until the connection process completes and **Next** becomes available.
8. On **Choose Languages**, leave **English** selected.
9. On **Choose Products**, scroll to the Windows products, clear the default selections, and select only the few products related to Windows 10 used for this lab.
10. On **Choose Classifications**, select:
    - Critical Updates
    - Definition Updates
    - Security Updates
    - Update Rollups
    - Update
    - Upgrades
11. On **Configure Sync Schedule**, retain:

    **Synchronize Manually**

12. On **Finished**, check:

    **Begin initial synchronization**

13. Click **Next**, then click **Finish** on the **What's Next** page.

**📸 Screenshot 3 — Selected Windows products and update classifications in the WSUS wizard**

![WSUS product and classification selection](screenshots/Screenshot%20(3).png)

### Step 3 — Monitor the Initial Synchronization and Review Available Updates

1. Open **Server Manager → Tools → Windows Server Update Services** again to open the Update Services console.
2. Expand:

   `DC-01 → Updates`

3. Confirm that the console displays the update views:
   - All Updates
   - Critical Updates
   - Security Updates
   - WSUS Updates
4. Select **Synchronizations** and review the synchronization status.
5. Select `DC-01` and monitor the synchronization progress.
6. Wait until synchronization reaches completion and the status becomes **Idle**.
7. Select **All Updates**.
8. Set the **Approval** filter to **Unapproved**.
9. Set the **Status** filter to **Any**.
10. Click **Refresh** and review the available updates.

**📸 Screenshot 4 — Initial synchronization completed and available updates displayed in WSUS**

![WSUS synchronization and available updates](screenshots/Screenshot%20(4).png)

### Step 4 — Create and Configure the WSUS_GPO

1. On `DC-01`, open **Server Manager → Tools → Group Policy Management**.
2. Right-click the `example.com` domain and create a new Group Policy Object named:

   `WSUS_GPO`

3. Create and link the GPO directly to the `example.com` domain root.
4. Right-click `WSUS_GPO` and select **Edit**.
5. In Group Policy Management Editor, navigate to:

   `Computer Configuration → Policies → Administrative Templates → Windows Components → Windows Update`

6. Open **Configure Automatic Updates**.
7. Set the policy to **Enabled**.
8. Under **Configure automatic updating**, select:

   **Auto download and schedule the install**

9. Check **Install during automatic maintenance**.
10. Configure the schedule:
    - **Schedule install day:** Every Sunday
    - **Schedule install time:** 3:00
11. Click **Apply → OK**.
12. Open **Specify intranet Microsoft update service location**.
13. Set the policy to **Enabled**.
14. Enter the following value for **Set the intranet update service for detecting updates**:

    `http://dc-01.example.com:8530`

15. Enter the same value for **Set the intranet statistics server**:

    `http://dc-01.example.com:8530`

16. Click **Apply → OK**.
17. Open **Automatic Updates detection frequency**, set it to **Enabled**, and configure the interval as:

    **1 hour**

18. Click **Apply → OK**.
19. Open **Allow Automatic Updates immediate installation**, set it to **Enabled**, and click **Apply → OK**.
20. Open **Turn on Software Notifications**, set it to **Enabled**, and click **Apply → OK**.
21. Review the enabled Windows Update policy settings.
22. Close Group Policy Management Editor and run the following command on `DC-01`:

    ```cmd
    gpupdate /force
    ```

**📸 Screenshot 5 — WSUS_GPO linked directly to the example.com domain root**

![WSUS_GPO domain link](screenshots/Screenshot%20(5).png)

**📸 Screenshot 6 — Windows Update policies configured in WSUS_GPO**

![WSUS Group Policy settings](screenshots/Screenshot%20(6).png)

### Step 5 — Detect CLIENT-01 in WSUS and Create a Computer Group

1. On `CLIENT-01`, which is already joined to `example.com`, sign in using the domain administrator account.
2. Open Command Prompt and run:

   ```cmd
   wuauclt /detectnow
   ```

3. Run the detection command several times.
4. Request a reporting cycle:

   ```cmd
   wuauclt /reportnow
   ```

5. Return to the WSUS console on `DC-01`.
6. Select **Computers → All Computers** and refresh the view.
7. Confirm that `client-01.example.com` appears in the computer list.
8. Right-click **All Computers** and select **Add Computer Group**.
9. Name the new group:

   `windows-10`

10. Right-click `client-01.example.com` and select **Change Membership**.
11. Check the `windows-10` group and confirm the change.

**📸 Screenshot 7 — CLIENT-01 detected by WSUS and assigned to the windows-10 group**

![CLIENT-01 in WSUS computer group](screenshots/Screenshot%20(7).png)

### Step 6 — Approve Updates for CLIENT-01 and Verify the Update Check

1. In the WSUS console, select **All Updates**.
2. Select a few updates to approve.
3. Approve the selected updates for the `windows-10` computer group.
4. Confirm that the **Approval Progress Result** displays **Success**.
5. Click **Close**.
6. On `CLIENT-01`, open Command Prompt and run:

   ```cmd
   gpupdate /force
   ```

7. Restart `CLIENT-01`.
8. After the restart, sign in as the domain administrator.
9. Open **Settings → Update & Security → Windows Update**.
10. Click **Check for Updates** and wait for the check to finish.
11. Confirm that Windows Update displays:

    **You're up to date**

**📸 Screenshot 8 — Selected updates approved for the windows-10 computer group**

![WSUS update approval result](screenshots/Screenshot%20(8).png)

**📸 Screenshot 9 — CLIENT-01 Windows Update check completed**

![CLIENT-01 reports You're up to date](screenshots/Screenshot%20(9).png)

### Step 7 — Detect CLIENT-02, Assign Its Group, and Verify Its Update Check

1. Start the domain-joined `CLIENT-02`.
2. Open Command Prompt and run the following detection command several times:

   ```cmd
   wuauclt /detectnow
   ```

3. Request reporting by running:

   ```cmd
   wuauclt /reportnow
   ```

4. Return to the WSUS console on `DC-01`.
5. Select **Computers → All Computers** and click **Refresh**.
6. Confirm that `client-02.example.com` appears in the list.
7. Right-click `client-02.example.com` and select **Change Membership**.
8. Select the `windows-10` computer group and confirm.
9. On `CLIENT-02`, open **Settings → Update & Security → Windows Update**.
10. Click **Check for Updates** and wait for the process to finish.
11. Confirm that Windows Update displays:

    **You're up to date**

12. Return to the WSUS console and select the `windows-10` computer group.
13. Refresh the view and confirm that both `client-01.example.com` and `client-02.example.com` are displayed with a reported status of **99%**.

**📸 Screenshot 10 — CLIENT-02 detected and assigned to the windows-10 group**

![CLIENT-02 in WSUS computer group](screenshots/Screenshot%20(10).png)

**📸 Screenshot 11 — Both clients displayed in the windows-10 group with 99% status**

![Both WSUS clients reporting in the computer group](screenshots/Screenshot%20(11).png)

## 🔎 Verification

The following checks were completed during the lab:

| Component | Verification |
|---|---|
| WSUS role installation | Post-installation tasks displayed **Configuration successfully completed** |
| WSUS upstream source | Microsoft Update selected |
| Initial synchronization | Completed; WSUS synchronization status returned to **Idle** |
| Products and classifications | Selected Windows 10-related products and the six chosen classifications |
| WSUS content directory | Configured as `C:\wsus` |
| WSUS client policy | `WSUS_GPO` linked to the `example.com` domain root |
| WSUS server URLs | Both policy URL fields set to `http://dc-01.example.com:8530` |
| CLIENT-01 | Detected by WSUS, assigned to `windows-10`, and checked for updates |
| CLIENT-02 | Detected by WSUS, assigned to `windows-10`, and checked for updates |
| Update approval | Selected updates approved for the `windows-10` group; approval result displayed **Success** |
| Windows Update on clients | Both clients displayed **You're up to date** |
| WSUS computer group | Both clients displayed with a reported status of **99%** |

## ⚠️ Important Notes

- DC-01 was rebuilt with a fresh Windows Server installation and configured again as the root domain controller for `example.com` before the successful WSUS installation and post-installation configuration.
- DC-01 requires internet connectivity to synchronize updates from Microsoft Update in this lab. CLIENT-01 and CLIENT-02 do not require direct internet connectivity; they use the internal WSUS server as their update source.
- The WSUS content directory is `C:\wsus`. The folder was created on DC-01 before installing the WSUS role.
- SQL Server Connectivity was left unchecked during WSUS role installation.
- The WSUS configuration wizard was set to synchronize directly from Microsoft Update, without a proxy server, and to synchronize manually.
- Only selected Windows 10-related products were retained. The selected classifications were Critical Updates, Definition Updates, Security Updates, Update Rollups, Update, and Upgrades.
- `WSUS_GPO` was linked directly to the `example.com` domain root, not to an Organizational Unit. The GPO's Scope page showed the domain link enabled and Authenticated Users in Security Filtering.
- The WSUS computer group `windows-10` was created manually in the WSUS console. CLIENT-01 and CLIENT-02 were assigned to it using **Change Membership**.
- Selected updates were approved for the `windows-10` group. This lab does not claim that every update in the WSUS catalog was approved.
- The clients were checked through **Settings → Update & Security → Windows Update** and displayed **You're up to date**.
- The 99% value is the status displayed for each client in the WSUS computer-group view. It is recorded as the observed console result and is not treated as proof that every approved update was installed.
- The commands `wuauclt /detectnow` and `wuauclt /reportnow` were used during this lab to request client detection and reporting.
- The lab uses HTTP on port 8530 for the intranet update service and statistics server URLs. HTTPS/SSL configuration was not part of this exercise.

## 🎯 Expected Result

DC-01 hosts a working WSUS installation, synchronizes the selected Windows update metadata and content from Microsoft Update, and provides an internal update source at `http://dc-01.example.com:8530`. The domain-linked `WSUS_GPO` configures domain computers to use that update service.

CLIENT-01 and CLIENT-02 are detected by WSUS, assigned to the `windows-10` computer group, and included in the update approval scope. Both clients complete their Windows Update checks and display **You're up to date** without requiring direct internet connectivity.

## 🌍 Real-World Use Case

Organizations often manage many Windows computers across departments and locations. Allowing every computer to independently obtain updates from the internet can make update control, bandwidth planning, and deployment tracking more difficult.

WSUS provides a central point from which administrators can synchronize selected updates, review them, approve them for computer groups, and monitor client reporting. For example, an IT team can approve updates for a test group before making the same updates available to a wider group of managed computers. Clients can retrieve approved content from the organization's internal WSUS server instead of connecting directly to Microsoft Update.

## 📌 Outcome

Installed the WSUS role on the rebuilt DC-01, configured the content directory as `C:\wsus`, completed post-installation configuration, and synchronized selected Windows 10-related updates from Microsoft Update. Created and linked `WSUS_GPO` directly to the `example.com` domain root and configured the Windows Update policies to use `http://dc-01.example.com:8530`. Created the `windows-10` WSUS computer group, detected and assigned CLIENT-01 and CLIENT-02, approved selected updates for the group, and verified that both clients displayed **You're up to date** without direct internet connectivity. The WSUS console displayed both clients with a reported status of 99%.

## 🙏 Acknowledgment

This lab is part of my Active Directory homelab learning journey. Thanks for taking the time to review my documentation.

## ✍️ Author's Note

This lab provided practical experience with deploying a centralized Windows update service in an Active Directory domain. Configuring the upstream source, selecting products and classifications, reviewing updates, creating a computer group, and approving updates helped connect WSUS administration with client-side Group Policy configuration.

The client tests also demonstrated an important infrastructure principle: domain-joined computers can use an internal update service without requiring each client to have its own direct internet connection, provided the WSUS server has synchronized the required update content and the clients can reach it on the configured internal service URL.

## ✅ Closing

The WSUS deployment and client verification in Lab 86 are complete. DC-01 synchronizes the selected updates from Microsoft Update and provides them to the domain-joined CLIENT-01 and CLIENT-02 through the internal WSUS service. Both clients completed their update checks successfully, and their reporting was verified in the WSUS console.
