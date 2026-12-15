# Lab 83: Active Directory Lightweight Directory Services (AD LDS)

## 🎯 Objective

Install and configure Active Directory Lightweight Directory Services (AD LDS) on a domain-joined member server, create a unique AD LDS instance named `instance01`, create an application directory partition, add a user object with custom attributes through ADSI Edit, install a replica AD LDS instance on a second member server, and verify that the user object is present on the replica.

## 🖥️ Lab Environment

- 🖥️ **Hypervisor:** VMware Workstation
- 🏢 **Operating System:** Windows Server 2022
- 🌐 **Active Directory Domain:** `example.com`
- 🏢 **Domain Controller:** `DC-01`
- 🖥️ **Primary AD LDS Server:** `ADLDS-01` (domain-joined member server)
- 🖥️ **Replica AD LDS Server:** `ADLDS-repl-1` (domain-joined member server)
- 🗄️ **Primary AD LDS Instance:** `instance01`
- 🗄️ **Replica AD LDS Instance:** `inst1`
- 🔌 **LDAP Port:** `50554`
- 🔐 **SSL Port:** `50555`
- 🧩 **Application Directory Partition:** `CN=instance01,DC=example,DC=com`
- 👤 **AD LDS User Object:** `Raymond`
- 🆔 **sAMAccountName:** `727`
- 🛠️ **Tools:** Server Manager, AD LDS Setup Wizard, ADSI Edit, and Active Directory Users and Computers (ADUC)

## 📚 Theory — Active Directory Lightweight Directory Services (AD LDS)

### 1. What Is AD LDS?

Active Directory Lightweight Directory Services (AD LDS) is a directory service that provides directory data storage and access for directory-enabled applications. It uses the same underlying directory technologies as Active Directory Domain Services (AD DS), but it does not require a domain controller or a domain to host each AD LDS instance.

AD LDS can run on a member server and can be configured independently of the domain directory. Applications can use an AD LDS directory to store application-specific identities and information without requiring those objects to be created as domain accounts in AD DS.

### 2. AD DS and AD LDS

AD DS provides the directory for a Windows domain, including domain users, computers, groups, and authentication services. AD LDS provides a separate directory store for applications that need directory services but do not require the full domain directory.

An AD LDS instance has its own directory database, configuration, and ports. Its directory objects are managed separately from the AD DS domain directory. Installing AD LDS on a domain member server does not turn that server into a domain controller.

### 3. AD LDS Instances

Multiple AD LDS instances can run on the same server or on different servers. Each instance is identified by its instance name and uses its configured LDAP and SSL ports to accept directory connections.

A unique instance is created as a new AD LDS directory service instance. A replica instance joins an existing configuration set and maintains a replicated copy of the directory partitions selected during setup.

In this lab, the primary instance is named `instance01` and the replica instance is named `inst1`. Both were configured with LDAP port `50554` and SSL port `50555` on their respective servers.

### 4. Application Directory Partitions

An application directory partition is a naming context used to store application-specific directory data. It can be created and managed independently of the domain naming context used by AD DS.

The primary instance in this lab creates the application directory partition:

```text
CN=instance01,DC=example,DC=com
```

The same partition is selected in the replica setup wizard so that its directory data is copied to the replica instance.

### 5. ADSI Edit and Directory Objects

ADSI Edit is a Microsoft Management Console (MMC) snap-in used to view and manage directory objects and attributes in AD DS and AD LDS. It allows an administrator to connect to a directory instance, browse naming contexts, create objects, and edit attribute values.

In this lab, ADSI Edit is used to connect to the AD LDS instance, create the `Raymond` user object under `CN=Users`, and configure its `mail`, `telephoneNumber`, and `displayName` attributes.

### 6. AD LDS Replication

AD LDS supports replication between instances that belong to the same configuration set. During replica installation, the administrator connects to an existing instance, supplies administrative credentials, and selects the application directory partitions to copy.

In this lab, `ADLDS-repl-1` is configured as a replica of the existing instance on `ADLDS-01`. The `CN=instance01,DC=example,DC=com` application directory partition is selected, and the `Raymond` object is then visible under `CN=Users` when ADSI Edit is connected to the replica.

## ⚙️ Lab Configuration

### Step 1 — Install the AD LDS Role on ADLDS-01

1. Sign in to the domain-joined member server `ADLDS-01`.
2. Open **Server Manager**.
3. Install the **Active Directory Lightweight Directory Services** role.
4. After the role installation completes, select **Run the Active Directory Lightweight Directory Services Setup Wizard**.

**📸 Screenshot 1 — AD LDS role installed on ADLDS-01**

[Open the Lab 83 screenshots folder](screenshots/)

### Step 2 — Create a Unique AD LDS Instance

1. On the Welcome page of the AD LDS Setup Wizard, review the information and click **Next**.
2. Under **Setup Options**, select **A unique instance** and click **Next**.
3. Under **Instance Name**, enter:

   `instance01`

4. Click **Next****.**
5. Under **Ports**, configure:
   - **LDAP port:** `50554`
   - **SSL port:** `50555`
6. Click **Next**.

**📸 Screenshot 2 — Unique instance name and LDAP/SSL port configuration**

[Open the Lab 83 screenshots folder](screenshots/)

### Step 3 — Create the Application Directory Partition

1. Under **Application Directory Partition**, select **Yes, create an application directory partition**.
2. Enter the partition name:

   `CN=instance01,DC=example,DC=com`

3. Click **Next**.

**📸 Screenshot 3 — Application directory partition configuration**

[Open the Lab 83 screenshots folder](screenshots/)

### Step 4 — Configure AD LDS File Locations and Service Account

1. Under **File Locations**, leave both the Data files and Data recovery files paths at their default location:

   `C:\Program Files\Microsoft ADAM\instance01\data`

2. Click **Next**.
3. Under **Service Account Selection**, leave **Network service account** selected.
4. Click **Next**.
5. Under **AD LDS Administrators**, leave **Currently logged on user: EXAMPLE\Administrator** selected.
6. Click **Next**.

### Step 5 — Select LDIF Files and Complete the Primary Instance Setup

1. Under **Importing LDIF Files**, select all the LDIF file name checkboxes.
2. Click **Next**.
3. Review the **Ready to Install** page.
4. Click **Next** and wait for the wizard to complete the configuration.
5. After the successful completion message appears, click **Finish**.

**📸 Screenshot 4 — Successful completion of the primary AD LDS instance setup**

[Open the Lab 83 screenshots folder](screenshots/)

### Step 6 — Connect to instance01 Using ADSI Edit

1. On `ADLDS-01`, open **Server Manager → Tools → ADSI Edit**.
2. Right-click **ADSI Edit** in the console tree and select **Connect to**.
3. In **Connection Settings**, enter the connection name:

   `instance01`

4. Click **OK**.
5. Confirm that the `instance01` connection appears in ADSI Edit.
6. Expand the connection and browse its directory objects.

**📸 Screenshot 5 — instance01 connected and expanded in ADSI Edit**

[Open the Lab 83 screenshots folder](screenshots/)

### Step 7 — Create the Raymond User Object in AD LDS

1. In ADSI Edit on `ADLDS-01`, expand the `instance01` connection.
2. Right-click **CN=Users**.
3. Select **New → Object**.
4. In **Create Object**, select **User** as the class and click **Next**.
5. For the **Common-Name** value, enter:

   `Raymond`

6. Click **Next**.
7. For the **SAM-Account-Name** value, enter:

   `727`

8. Click **Next**, then click **Finish**.
9. Confirm that the new object appears as **CN=Raymond** under **CN=Users**.

**📸 Screenshot 6 — Raymond user object created under CN=Users in ADSI Edit**

[Open the Lab 83 screenshots folder](screenshots/)

### Step 8 — Configure Raymond's Directory Attributes

1. In ADSI Edit, right-click **CN=Raymond** and select **Properties**.
2. Select the `mail` attribute and click **Edit**.
3. Enter the value:

   `Raymond@mail.com`

4. Click **OK**, then click **Apply** and **OK**.
5. Select the `telephoneNumber` attribute and click **Edit**.
6. Enter the telephone number used in the lab, click **OK**, then click **Apply** and **OK**.
7. Select the `displayName` attribute and click **Edit**.
8. Enter:

   `Raymond`

9. Click **OK**, then click **Apply** and **OK**.

**📸 Screenshot 7 — Raymond object properties showing the configured attributes**

[Open the Lab 83 screenshots folder](screenshots/)

### Step 9 — Verify Raymond in Active Directory Users and Computers on DC-01

1. Sign in to `DC-01`.
2. Open **Server Manager → Tools → Active Directory Users and Computers**.
3. Expand the `example.com` domain and select the **Users** container.
4. Locate the `Raymond` user object.
5. Right-click **Raymond** and select **Properties**.
6. Open the **General** tab.
7. Verify that the email address, telephone number, and display name are visible with the values configured during the lab.

**📸 Screenshot 8 — Raymond visible in the Users container on DC-01 with the configured attributes**

[Open the Lab 83 screenshots folder](screenshots/)

### Step 10 — Install the AD LDS Role on ADLDS-repl-1

1. Create another domain member server named `ADLDS-repl-1` in the `example.com` domain.
2. Sign in to `ADLDS-repl-1`.
3. Open **Server Manager** and install the **Active Directory Lightweight Directory Services** role.
4. After installation completes, select **Run the Active Directory Lightweight Directory Services Setup Wizard**.
5. Review the Welcome page and click **Next**.

### Step 11 — Configure ADLDS-repl-1 as a Replica of the Existing Instance

1. Under **Setup Options**, select **A replica of an existing instance** and click **Next**.
2. Under **Instance Name**, enter:

   `inst1`

3. Click **Next**.
4. Under **Ports**, configure:
   - **LDAP port:** `50554`
   - **SSL port:** `50555`
5. Click **Next**.
6. Under **Joining a Configuration Set**, click **Browse**.
7. In **Select Computer**, click **Advanced**, then click **Find Now**.
8. Select **ADLDS-01** from the search results and click **OK**.
9. Confirm the selected computer name and enter the LDAP port:

   `50554`

10. Click **Next**.
11. Under **Administrative Credentials for the Configuration Set**, leave **Currently logged on user: EXAMPLE\Administrator** selected.
12. Click **Next**.

**📸 Screenshot 9 — Replica configuration set connected to ADLDS-01**

[Open the Lab 83 screenshots folder](screenshots/)

### Step 12 — Select the Application Directory Partition to Copy

1. Under **Copying Active Directory Partitions**, select the checkbox for:

   `CN=instance01,DC=example,DC=com`

2. Click **Next**.
3. Under **File Locations**, leave both Data files and Data recovery files at:

   `C:\Program Files\Microsoft ADAM\instance01\data`

4. Click **Next**.
5. Under **Service Account Selection**, leave **Network service account** selected.
6. Click **Next**.
7. Under **AD LDS Administrators**, leave **Currently logged on user: EXAMPLE\Administrator** selected.
8. Click **Next**.

**📸 Screenshot 10 — Application directory partition selected for replication**

[Open the Lab 83 screenshots folder](screenshots/)

### Step 13 — Complete the Replica Installation

1. Review the **Ready to Install** page.
2. Click **Next** and wait for the replica configuration to complete successfully.
3. When the wizard reports successful completion, click **Finish**.

**📸 Screenshot 11 — Successful completion of the AD LDS replica setup**

[Open the Lab 83 screenshots folder](screenshots/)

### Step 14 — Verify the Raymond Object on the Replica Instance

1. On `ADLDS-repl-1`, open **Server Manager → Tools → ADSI Edit**.
2. Right-click **ADSI Edit** and select **Connect to**.
3. In **Connection Settings**, enter the connection name:

   `inst01`

4. Click **OK**.
5. Expand the `inst01` connection.
6. Expand **CN=Users**.
7. Confirm that the **CN=Raymond** user object is present on the replica instance.

**📸 Screenshot 12 — Raymond object visible under CN=Users on the replica instance**

[Open the Lab 83 screenshots folder](screenshots/)

## 🔎 Verification

- Confirm that the AD LDS role was installed on `ADLDS-01`.
- Confirm that the unique AD LDS instance `instance01` was created.
- Confirm that LDAP port `50554` and SSL port `50555` were configured.
- Confirm that the application directory partition `CN=instance01,DC=example,DC=com` was created.
- Confirm that the default data and recovery file paths were retained.
- Confirm that Network Service and `EXAMPLE\Administrator` were retained for the service account and AD LDS administrator selections.
- Confirm that all LDIF file checkboxes were selected during primary instance setup.
- Confirm that ADSI Edit connected successfully to `instance01`.
- Confirm that the `Raymond` user object was created under `CN=Users` with sAMAccountName `727`.
- Confirm that the `mail`, `telephoneNumber`, and `displayName` attributes were configured on Raymond.
- Confirm the observed Raymond entry and its configured attributes in the `example.com` Users container on DC-01.
- Confirm that the AD LDS role was installed on `ADLDS-repl-1`.
- Confirm that the replica instance `inst1` joined the configuration set hosted by `ADLDS-01`.
- Confirm that the application directory partition was selected during replica setup.
- Confirm that ADSI Edit on the replica server displayed `CN=Raymond` under `CN=Users`.

## ⚠️ Important Notes

- The primary AD LDS instance is named `instance01`; the replica instance is named `inst1`.
- Both instances use LDAP port `50554` and SSL port `50555` on their respective servers.
- The application directory partition configured in this lab is `CN=instance01,DC=example,DC=com`.
- The Data files and Data recovery files paths were left at the wizard-provided location on both servers: `C:\Program Files\Microsoft ADAM\instance01\data`.
- The service account selection was left as **Network service account**, and the AD LDS administrator selection was left as the currently logged-on account `EXAMPLE\Administrator`.
- The Raymond object and its three configured attributes were observed in ADUC on DC-01 during this lab. This documents the observed result without assuming an additional synchronization mechanism beyond the steps performed.
- The replica verification was performed by connecting ADSI Edit on `ADLDS-repl-1` to the replica instance and confirming that `CN=Raymond` was present under `CN=Users`.

## 🎯 Expected Result

The AD LDS role is installed on both domain member servers. The primary server `ADLDS-01` hosts the unique instance `instance01` with the application directory partition `CN=instance01,DC=example,DC=com`. The `Raymond` object is created under `CN=Users` with sAMAccountName `727` and the configured email, telephone number, and display name.

The second server `ADLDS-repl-1` hosts the replica instance `inst1`, joined to the configuration set on `ADLDS-01`. ADSI Edit on the replica displays the `Raymond` object under `CN=Users`. The Raymond object and configured attributes are also observed in the `example.com` Users container on DC-01 during this exercise.

## 🌍 Real-World Use Case

Organizations can use AD LDS when an application needs a directory for storing application-specific users, groups, or configuration data without placing every application object in the organization's main AD DS domain directory. Separate AD LDS instances can support different applications or environments, while replica instances can provide additional directory availability and distribute directory access.

For example, an enterprise application can use an AD LDS instance to store application identities and attributes while the organization's AD DS domain continues to manage Windows domain accounts, computers, and domain authentication.

## 📌 Outcome

Installed AD LDS on `ADLDS-01` and created the unique instance `instance01) using LDAP port `50554`, SSL port `50555`, and the application directory partition `CN=instance01,DC=example,DC=com`. Connected ADSI Edit to the instance, created the `Raymond` user object with sAMAccountName `727`, and configured its `mail`, `telephoneNumber`, and `displayName` attributes. Observed Raymond with the configured attributes in the Users container on DC-01. Installed AD LDS on `ADLDS-repl-1`, configured the replica instance `inst1` to join the configuration set on `ADLDS-01), selected the application directory partition for copying, and verified that Raymond was present under `CN=Users` in ADSI Edit on the replica.

## 🙏 Acknowledgment

This lab is part of my Active Directory homelab learning journey. Thanks for taking the time to review my documentation.

## ✍️ Author's Note

This lab provided practical experience with installing AD LDS, creating a unique directory instance, managing application directory partitions, and working with directory objects and attributes through ADSI Edit. Configuring a second server as a replica and verifying the Raymond object helped demonstrate the instance and replication workflow used in an AD LDS environment.

## ✅ Closing

The AD LDS primary instance and replica instance were successfully configured on the two domain member servers. The Raymond directory object and its configured attributes were created and inspected, and the presence of Raymond under `CN=Users` was verified on the replica instance.
