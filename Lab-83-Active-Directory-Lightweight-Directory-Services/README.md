# Lab 83: Active Directory Lightweight Directory Services (AD LDS)

## 🎯 Objective

Install and configure Active Directory Lightweight Directory Services (AD LDS) on a domain-joined member server, create a unique instance and an application directory partition, create a user object and configure its attributes through ADSI Edit, configure a second member server as a replica of the existing AD LDS instance, and verify the user object on the replica.

## 🖥️ Lab Environment

- 🖥️ **Hypervisor:** VMware Workstation
- 🏢 **Operating System:** Windows Server 2022
- 🌐 **Active Directory Domain:** `example.com`
- 🖥️ **Domain Controller:** `DC-01`
- 🖥️ **Primary AD LDS Server:** `ADLDS-01` (domain member server)
- 🖥️ **Replica AD LDS Server:** `ADLDS-repl-1` (domain member server)
- 🧩 **Primary AD LDS Instance:** `instance01`
- 🧩 **Replica AD LDS Instance:** `inst1`
- 🔌 **LDAP Port:** `50554`
- 🔐 **SSL Port:** `50555`
- 🗂️ **Application Directory Partition:** `CN=instance01,DC=example,DC=com`
- 👤 **Directory User Object:** `Raymond`
- 🆔 **sAMAccountName:** `727`
- 🛠️ **Tools:** Server Manager, AD LDS Setup Wizard, ADSI Edit, and Active Directory Users and Computers (ADUC)

## 📚 Theory — Active Directory Lightweight Directory Services (AD LDS)

### 1. What Is AD LDS?

Active Directory Lightweight Directory Services (AD LDS) is a directory service that provides directory data storage and access for directory-enabled applications. It uses many of the same directory concepts and technologies as Active Directory Domain Services (AD DS), but it does not require a domain controller to host an application directory.

AD LDS can run on a domain member server or a standalone server. Applications can use an AD LDS directory to store application-specific identities and information separately from the domain directory.

### 2. AD DS and AD LDS

AD DS provides the directory used by a Windows domain, including domain users, computers, groups, and domain authentication. AD LDS provides a separate directory store for applications that need LDAP directory services without requiring their application data to be part of the AD DS domain directory.

An AD LDS instance has its own directory data and configuration. Installing AD LDS on a domain member server does not promote that server to a domain controller.

### 3. AD LDS Instances and Ports

An AD LDS instance is an independent directory-service instance with its own instance name, configuration, data, and connection ports. Multiple instances can run on the same server or on different servers, provided their port configurations do not conflict.

The LDAP port is used for LDAP directory connections. The SSL port is used for LDAP connections protected by SSL/TLS. This lab configures the primary instance as `instance01` and the replica instance as `inst1`, using LDAP port `50554` and SSL port `50555` on each server.

### 4. Application Directory Partitions

An application directory partition is a naming context used to store application-specific directory data. It can be created independently of the domain naming context used by AD DS.

The application directory partition created in this lab is:

```text
CN=instance01,DC=example,DC=com
```

This partition is selected during replica setup so that its directory data is copied to the replica instance.

### 5. ADSI Edit and Directory Objects

ADSI Edit is a Microsoft Management Console (MMC) snap-in used to view and manage directory objects and attributes in AD DS and AD LDS. An administrator can connect to a directory instance, browse its naming contexts, create objects, and edit attribute values.

In this lab, ADSI Edit is used to connect to `instance01`, create the `Raymond` user object under `CN=Users`, and configure its `mail`, `telephoneNumber`, and `displayName` attributes.

### 6. AD LDS Replication

AD LDS supports replication between instances that belong to the same configuration set. When configuring a replica, the administrator connects to an existing instance, provides administrative credentials, and selects the application directory partitions to copy.

In this lab, `ADLDS-repl-1` is configured as a replica of the existing instance on `ADLDS-01`. The application directory partition `CN=instance01,DC=example,DC=com` is selected, and the `Raymond` object is verified under `CN=Users` through ADSI Edit on the replica.

## ⚙️ Lab Configuration

### Step 1 — Install AD LDS on ADLDS-01

1. Sign in to the domain-joined member server `ADLDS-01`.
2. Open **Server Manager → Manage → Add Roles and Features**.
3. Select **Active Directory Lightweight Directory Services** and complete the role installation.
4. After installation, select **Run the Active Directory Lightweight Directory Services Setup Wizard**.
5. Read the Welcome page and click **Next**.

**📸 Screenshot 1 — AD LDS role installed on ADLDS-01**

![AD LDS role installed on ADLDS-01](screenshots/Screenshot%20(1).png)

### Step 2 — Create the Unique AD LDS Instance

1. Under **Setup Options**, select **A unique instance** and click **Next**.
2. Under **Instance Name**, enter:

   `instance01`

3. Click **Next**.
4. Under **Ports**, configure:
   - **LDAP port:** `50554`
   - **SSL port:** `50555`
5. Click **Next**.

**📸 Screenshot 2 — Unique instance name and LDAP/SSL port configuration**

![AD LDS instance name and ports](screenshots/Screenshot%20(2).png)

### Step 3 — Create the Application Directory Partition

1. Under **Application Directory Partition**, select **Yes, create an application directory partition**.
2. Enter the partition name:

   `CN=instance01,DC=example,DC=com`

3. Click **Next**.
4. Under **File Locations**, leave the Data file and Data recovery file paths at:

   `C:\Program Files\Microsoft ADAM\instance01\data`

5. Click **Next**.

**📸 Screenshot 3 — Application directory partition and file locations**

![Application directory partition and file locations](screenshots/Screenshot%20(3).png)

### Step 4 — Configure the Service Account and AD LDS Administrator

1. Under **Service Account Selection**, leave **Network service account** selected.
2. Click **Next**.
3. Under **AD LDS Administrators**, leave **Currently logged on user: EXAMPLE\Administrator** selected.
4. Click **Next**.
5. Under **Importing LDIF Files**, select all the LDIF file name checkboxes.
6. Click **Next**.
7. Review the **Ready to Install** page and click **Next**.
8. Wait for the setup wizard to complete successfully, then click **Finish**.

**📸 Screenshot 4 — Primary AD LDS instance setup completed successfully**

![Primary AD LDS instance setup completed](screenshots/Screenshot%20(4).png)

### Step 5 — Connect to instance01 Using ADSI Edit

1. On `ADLDS-01`, open **Server Manager → Tools → ADSI Edit**.
2. Right-click **ADSI Edit** in the console tree and select **Connect to**.
3. In **Connection Settings**, enter the connection name:

   `instance01`

4. Click **OK**.
5. Expand the `instance01` connection and review the directory objects.

**📸 Screenshot 5 — instance01 connected and expanded in ADSI Edit**

![instance01 connected in ADSI Edit](screenshots/Screenshot%20(5).png)

### Step 6 — Create the Raymond User Object

1. In ADSI Edit, expand the `instance01` connection.
2. Right-click **CN=Users** and select **New → Object**.
3. In **Create Object**, select **User** as the class and click **Next**.
4. For the **Common-Name** value, enter:

   `Raymond`

5. Click **Next**.
6. For the **SAM-Account-Name** value, enter:

   `727`

7. Click **Next**, then click **Finish**.
8. Confirm that **CN=Raymond** appears under **CN=Users**.

**📸 Screenshot 6 — Raymond user object created in the AD LDS instance**

![Raymond object created in ADSI Edit](screenshots/Screenshot%20(6).png)

### Step 7 — Configure Raymond's Attributes

1. Right-click **CN=Raymond** and select **Properties**.
2. Select the **mail** attribute and click **Edit**.
3. Enter:

   `Raymond@mail.com`

4. Click **OK**, then **Apply** and **OK**.
5. Select the **telephoneNumber** attribute and click **Edit**.
6. Enter the telephone number configured during the lab. Click **OK**, then **Apply** and **OK**.
7. Select the **displayName** attribute and click **Edit**.
8. Enter:

   `Raymond`

9. Click **OK**, then **Apply** and **OK**.

**📸 Screenshot 7 — Raymond object properties with the configured attributes**

![Raymond attributes in ADSI Edit](screenshots/Screenshot%20(7).png)

### Step 8 — View Raymond in ADUC on DC-01

1. Sign in to `DC-01`.
2. Open **Server Manager → Tools → Active Directory Users and Computers**.
3. Expand the `example.com` domain and select the **Users** container.
4. Locate **Raymond**.
5. Right-click **Raymond** and select **Properties**.
6. Open the **General** tab.
7. Observe the mail address, telephone number, and display name values configured during the lab.

**📸 Screenshot 8 — Raymond and the configured attributes visible in ADUC on DC-01**

![Raymond in ADUC on DC-01](screenshots/Screenshot%20(8).png)

### Step 9 — Install AD LDS on ADLDS-repl-1

1. Create the additional domain member server `ADLDS-repl-1` for the `example.com` domain.
2. Sign in to `ADLDS-repl-1`.
3. Open **Server Manager → Manage → Add Roles and Features**.
4. Select **Active Directory Lightweight Directory Services** and complete the role installation.
5. Select **Run the Active Directory Lightweight Directory Services Setup Wizard**.
6. Read the Welcome page and click **Next**.

### Step 10 — Configure a Replica of the Existing Instance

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
9. Confirm the computer name and enter the LDAP port of the existing instance:

   `50554`

10. Click **Next**.
11. Under **Administrative Credentials for the Configuration Set**, leave **Currently logged on user: EXAMPLE\Administrator** selected.
12. Click **Next**.

**📸 Screenshot 9 — Replica instance joined to the configuration set on ADLDS-01**

![Replica configuration set connection](screenshots/Screenshot%20(9).png)

### Step 11 — Select the Application Directory Partition and Complete Replica Setup

1. Under **Copying Active Directory Partitions**, select:

   `CN=instance01,DC=example,DC=com`

2. Click **Next**.
3. Under **File Locations**, leave the Data files and Data recovery files paths at:

   `C:\Program Files\Microsoft ADAM\instance01\data`

4. Click **Next**.
5. Under **Service Account Selection**, leave **Network service account** selected and click **Next**.
6. Under **AD LDS Administrators**, leave **Currently logged on user: EXAMPLE\Administrator** selected and click **Next**.
7. Review the **Ready to Install** page and click **Next**.
8. Wait for the wizard to complete successfully, then click **Finish**.

**📸 Screenshot 10 — Application directory partition selected and replica setup completed**

![AD LDS replica setup completed](screenshots/Screenshot%20(10).png)

### Step 12 — Verify Raymond on the Replica Instance

1. On `ADLDS-repl-1`, open **Server Manager → Tools → ADSI Edit**.
2. Right-click **ADSI Edit** and select **Connect to**.
3. In **Connection Settings**, enter the connection name:

   `inst01`

4. Click **OK**.
5. Expand the `inst01` connection.
6. Expand **CN=Users**.
7. Confirm that **CN=Raymond** is present in the replica instance.

**📸 Screenshot 11 — Raymond object visible under CN=Users in the replica ADSI Edit connection**

![Raymond object on the AD LDS replica](screenshots/Screenshot%20(11).png)

## 🔎 Verification

- Confirm that the AD LDS role was installed on `ADLDS-01`.
- Confirm that the unique instance `instance01` was created with LDAP port `50554` and SSL port `50555`.
- Confirm that the application directory partition `CN=instance01,DC=example,DC=com` was created.
- Confirm that the Data file and Data recovery file paths were left at the wizard-provided location.
- Confirm that Network Service was selected as the service account and `EXAMPLE\Administrator` was selected as the AD LDS administrator.
- Confirm that all LDIF file checkboxes were selected during primary instance setup.
- Confirm that ADSI Edit connected to `instance01`.
- Confirm that the `Raymond` user object was created under `CN=Users` with sAMAccountName `727`.
- Confirm that the `mail`, `telephoneNumber`, and `displayName` attributes were configured.
- Confirm that Raymond and the configured attributes were visible in ADUC on DC-01, as observed during the lab.
- Confirm that AD LDS was installed on `ADLDS-repl-1` and configured as a replica of the existing instance on `ADLDS-01`.
- Confirm that the application directory partition was selected during replica setup.
- Confirm that ADSI Edit on the replica displayed `CN=Raymond` under `CN=Users`.

## ⚠️ Important Notes

- The primary AD LDS instance is named `instance01`; the replica instance is named `inst1`.
- Both instances were configured with LDAP port `50554` and SSL port `50555` on their respective servers.
- The application directory partition configured in this lab is `CN=instance01,DC=example,DC=com`.
- The Data file and Data recovery file paths were left at `C:\Program Files\Microsoft ADAM\instance01\data` on both servers.
- The service account was left as **Network service account**, and the AD LDS administrator was left as the currently logged-on user `EXAMPLE\Administrator`.
- Raymond's telephone number is not reproduced in this README; the value configured during the lab is represented in the screenshot evidence.
- Raymond and the three configured attributes were observed in the `example.com` Users container in ADUC on DC-01. This records the observed result without assuming an unverified mechanism for how the AD DS object appeared.
- The replica verification was performed by connecting to the replica instance through ADSI Edit and confirming that `CN=Raymond` was present under `CN=Users`.

## 🎯 Expected Result

The AD LDS role is installed on both domain member servers. The primary server `ADLDS-01` hosts the unique instance `instance01` with LDAP port `50554`, SSL port `50555`, and application directory partition `CN=instance01,DC=example,DC=com`. The `Raymond` user object is created under `CN=Users` with sAMAccountName `727` and the configured mail, telephone number, and display name attributes.

The second server, `ADLDS-repl-1`, hosts the replica instance `inst1`, joined to the configuration set on `ADLDS-01`. ADSI Edit on the replica displays the `Raymond` object under `CN=Users`. Raymond and the configured attributes are also observed in ADUC on DC-01 during this exercise.

## 🌍 Real-World Use Case

Organizations can use AD LDS when an application needs an LDAP directory for application-specific users, groups, or configuration data without placing every application object in the organization's main AD DS domain directory. Separate AD LDS instances can support different applications or environments, while replica instances can provide another directory instance for replicated application data.

For example, an enterprise application can use an AD LDS instance to store application identities and attributes while the organization's AD DS domain continues to manage Windows domain accounts, computers, and domain authentication.

## 📌 Outcome

Installed AD LDS on `ADLDS-01` and created the unique instance `instance01` using LDAP port `50554`, SSL port `50555`, and application directory partition `CN=instance01,DC=example,DC=com`. Connected ADSI Edit to the instance, created the `Raymond` user object with sAMAccountName `727`, and configured its `mail`, `telephoneNumber`, and `displayName` attributes. Observed Raymond with the configured attributes in ADUC on DC-01. Installed AD LDS on `ADLDS-repl-1`, configured the replica instance `inst1` to join the configuration set on `ADLDS-01`, selected the application directory partition, and verified that Raymond was present under `CN=Users` in ADSI Edit on the replica.

## 🙏 Acknowledgment

This lab is part of my Active Directory homelab learning journey. Thanks for taking the time to review my documentation.

## ✍️ Author's Note

This lab provided practical experience with installing AD LDS, creating a unique directory instance, managing an application directory partition, and working with directory objects and attributes through ADSI Edit. Configuring a second server as a replica and verifying the Raymond object helped demonstrate the AD LDS instance and replication workflow.

## ✅ Closing

The primary AD LDS instance was configured on `ADLDS-01`, the Raymond directory object and its attributes were created, and the replica instance was deployed on `ADLDS-repl-1`. The Raymond object was verified under `CN=Users` in the replica through ADSI Edit, completing the practical AD LDS installation and replication exercise.
