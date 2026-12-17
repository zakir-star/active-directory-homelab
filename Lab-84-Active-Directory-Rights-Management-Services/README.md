# Lab 84: Active Directory Rights Management Services (AD RMS)

## 🎯 Objective

Install and configure Active Directory Rights Management Services (AD RMS) on DC-01, prepare domain users and an AD RMS service account, create a domain certificate through IIS, configure a new AD RMS root cluster using Windows Internal Database, and understand how protected documents can be assigned different usage rights for different domain users.

> **Practical scope:** The server-side AD RMS deployment and management-console connection were completed. The planned Microsoft Word client demonstration is documented as a proposed test scenario only; it was not performed because Microsoft Word or Excel was not available on CLIENT-01.

## 🖥️ Lab Environment

- 🖥️ **Hypervisor:** VMware Workstation
- 🏢 **Operating System:** Windows Server 2022
- 🌐 **Active Directory Domain:** `example.com`
- 🖥️ **Domain Controller / AD RMS Server:** `DC-01`
- 🌐 **AD RMS Cluster URL:** `https://dc-01.example.com`
- 🏢 **Organizational Unit:** `ADRMS`
- 👤 **Domain Users:** `bob`, `brandon`, `david`, and `zak_admin`
- 👤 **AD RMS Service Account:** `zak_admin@example.com`
- 🗂️ **Shared Folder:** `C:\\ADRMS_DOC`
- 🔐 **Server Certificate Common Name:** `RMS`
- 🏷️ **Licensor Certificate Name:** `DC-01`
- 🗄️ **Configuration Database:** Windows Internal Database
- 🛠️ **Tools:** Server Manager, Active Directory Users and Computers (ADUC), Active Directory Certificate Services, IIS Manager, and Active Directory Rights Management Services

## 📚 Theory — Active Directory Rights Management Services (AD RMS)

### 1. What Is AD RMS?

Active Directory Rights Management Services (AD RMS) is an information-protection technology in Windows Server. It helps organizations protect sensitive digital information by controlling how authorized users can use protected content.

Instead of relying only on the location of a file or the permissions of a shared folder, AD RMS applies usage rights to the content itself. A document can be configured so that one user can view it, another can edit it, and an unauthorized user cannot open its protected contents.

### 2. AD RMS and Information Rights Management (IRM)

Information Rights Management (IRM) is the document-protection experience used by supported applications, such as Microsoft Office, to apply and enforce usage rights.

When an author protects a supported document, the document is associated with a rights policy. When another user opens it, the application communicates with the AD RMS infrastructure to obtain the required rights. The application then enforces the permissions granted to that user.

Depending on the rights assigned, a user may be allowed to view, edit, print, copy, or perform other permitted actions. Rights depend on the policy applied to the document and the capabilities of the application.

### 3. AD RMS Cluster

An AD RMS cluster is the group of AD RMS servers that provides rights-management services for an organization. The cluster handles requests related to publishing and obtaining licenses for protected content.

A root cluster is the first AD RMS cluster deployed in an organization. It provides the initial rights-management infrastructure and can be extended with additional servers when the design requires it.

This lab creates a new AD RMS root cluster on DC-01 and uses the cluster address `https://dc-01.example.com`.

### 4. AD RMS Service Account

AD RMS requires a domain account to run its service components. The account specified during cluster configuration is used by AD RMS to access the resources required by the service.

In this lab, the domain account `zak_admin@example.com` is specified as the AD RMS service account. The account was also added to the Enterprise Admins group during the lab preparation.

In a production deployment, service-account selection and privileges should follow Microsoft's deployment guidance and the organization's least-privilege requirements. An administrative group membership should not be treated as a substitute for assigning document usage rights.

### 5. Certificates and HTTPS

AD RMS uses certificates to establish trusted, protected communication and to support its rights-management functions. The cluster address in this lab uses HTTPS, so a suitable server certificate is selected during AD RMS configuration.

A domain certificate named `RMS` is requested through IIS Manager. Its subject details are configured for the lab, and the resulting certificate is selected in the AD RMS Server Certificate page.

The certificate name used in IIS and the cluster's HTTPS address must be planned consistently so clients can connect to the service using the intended fully qualified domain name.

### 6. AD RMS Cluster Key Storage

During cluster configuration, AD RMS creates and protects key material used by the cluster. The cluster key is essential to the operation of the rights-management infrastructure.

This lab uses **AD RMS centrally managed key storage** and supplies a cluster key password during setup. The password is a lab secret and is intentionally not reproduced in this documentation.

### 7. Service Connection Point (SCP)

The AD RMS Service Connection Point (SCP) is published in Active Directory so domain-joined clients can discover the AD RMS cluster.

During configuration, the option to register the SCP immediately is retained. This allows supported domain clients and applications to locate the AD RMS service through Active Directory.

### 8. AD RMS Rights vs. Share and NTFS Permissions

Share and NTFS permissions control access to a file or folder at the file-server level. AD RMS usage rights control what an authorized user can do with the protected content after the file is accessed.

These controls work at different layers:

- **Share permissions:** Control access through the network share.
- **NTFS permissions:** Control access to files and folders on the file system.
- **AD RMS usage rights:** Control permitted actions on the protected document, such as viewing or editing.

Granting Everyone Full Control on a share does not grant every user permission to open the protected contents of an AD RMS document. Conversely, granting a user AD RMS rights does not automatically give that user the share or NTFS permissions required to retrieve the file.

### 9. Planned Document-Protection Scenario

The intended client demonstration uses a document created by `bob` and stored in the shared `ADRMS_DOC` folder. The author would apply AD RMS/IRM protection in a supported Microsoft Office application and assign the following usage rights:

| Domain user | Intended document rights |
|---|---|
| `bob` | Document author |
| `david` | Read-only |
| `zak_admin` | Read and change |
| `brandon` | No rights granted |

When the protected document is opened by an authorized user, the Office application should enforce the rights granted by the document's RMS policy. A user without rights should be denied access to the protected content.

This is the planned behavior for the lab. The client-side steps and results have not yet been tested in this environment.

## ⚙️ Lab Configuration

### Step 1 — Create and Share the ADRMS_DOC Folder on DC-01

1. Sign in to `DC-01` using the domain administrator account.
2. Open the `C:\` drive.
3. Create a folder named:

   `ADRMS_DOC`

4. Open the folder's sharing settings.
5. Share the folder with **Everyone** and grant **Full Control** at the share-permission level.
6. Confirm the folder is shared.

**📸 Screenshot 1 — ADRMS_DOC folder and its sharing configuration on DC-01**

![ADRMS_DOC folder and sharing configuration](screenshots/Screenshot%20(1).png)

> The Everyone Full Control share setting is used for this isolated lab scenario. It is not a recommended default for a production file share. NTFS permissions remain a separate access-control layer.

### Step 2 — Create the ADRMS Organizational Unit and Domain Users

1. On `DC-01`, open **Server Manager → Tools → Active Directory Users and Computers**.
2. Expand the `example.com` domain.
3. Create a new Organizational Unit named:

   `ADRMS`

4. Inside the `ADRMS` OU, create these four domain user accounts:
   - `bob`
   - `brandon`
   - `david`
   - `zak_admin`

5. Right-click the `zak_admin` account and select **Properties**.
6. Open the **Member Of** tab and click **Add**.
7. Add the account to:

   `Enterprise Admins`

8. Select all four users, right-click, and open **Properties**.
9. On the **General** tab, enable the **E-mail** field.
10. Enter the following value:

    `%username%@example.com`

11. Click **Apply**, then **OK**.

**📸 Screenshot 2 — ADRMS OU, domain users, and user account configuration**

![ADRMS OU and users](screenshots/Screenshot%20(2).png)

### Step 3 — Install Active Directory Certificate Services

1. On `DC-01`, open **Server Manager → Manage → Add Roles and Features**.
2. Select **Active Directory Certificate Services**.
3. Select the following role services during installation:
   - Certification Authority
   - Certification Authority Web Enrollment
   - Certificate Enrollment Policy Web Service
   - Certificate Enrollment Web Service
4. Complete the role installation.
5. Open the AD CS configuration wizard.
6. Configure the Certification Authority as an **Enterprise Root CA**.
7. Complete the CA configuration.

**📸 Screenshot 3 — Active Directory Certificate Services role installation and CA configuration**

![AD CS installation and CA configuration](screenshots/Screenshot%20(5).png)

### Step 4 — Create the RMS Domain Certificate Through IIS

1. On `DC-01`, open **Server Manager → Tools → Internet Information Services (IIS) Manager**.
2. Select the server entry:

   `DC-01 (EXAMPLE\\Administrator)`

3. Double-click **Server Certificates**.
4. Select **Create Domain Certificate**.
5. Enter the certificate subject information:

   | Field | Value |
   |---|---|
   | Common name | `RMS` |
   | Organization | `IT` |
   | Organizational unit | `ADRMS` |
   | City/locality | `GUWAHATI` |
   | State/province | `ASSAM` |
   | Country/region | `IN` |

6. Continue through the wizard and complete the domain certificate request.

**📸 Screenshot 4 — RMS domain certificate create through IIS Manager**

![RMS domain certificate in IIS](screenshots/Screenshot%20(6).png)

### Step 5 — Install the AD RMS Server Role

1. On `DC-01`, open **Server Manager → Manage → Add Roles and Features**.
2. Select **Active Directory Rights Management Services**.
3. Complete the role installation.
4. After installation, select **Perform additional configuration** to launch the AD RMS configuration wizard.

**📸 Screenshot 5 — AD RMS role installation completed on DC-01**

![AD RMS role installation](screenshots/Screenshot%20(8).png)

### Step 6 — Create a New AD RMS Root Cluster

1. In the AD RMS configuration wizard, review the initial page and click **Next**.
2. Under **AD RMS Cluster**, select:

   **Create a new AD RMS root cluster**

3. Click **Next**.

### Step 7 — Configure the AD RMS Database

1. On the **Configuration Database** page, select:

   **Use Windows Internal Database on this server**

2. Click **Next**.

### Step 8 — Specify the AD RMS Service Account

1. On the **Server Account** page, select **Specify**.
2. Enter the domain account:

   `zak_admin@example.com`

3. Supply the account password and confirm the credentials.
4. Click **Next**.

### Step 9 — Configure Cryptographic Mode and Cluster Key Storage

1. On the **Cryptographic Mode** page, retain:

   **Cryptographic Mode 2**

2. Click **Next**.
3. On the **Cluster Key Storage** page, retain:

   **Use AD RMS centrally managed key storage**

4. Click **Next**.
5. On the **Cluster Key Password** page, enter and confirm the cluster key password.
6. Click **Next**.

### Step 10 — Select the IIS Website and Configure the Cluster Address

1. On the **Cluster Web Site** page, select:

   **Default Web Site**

2. Click **Next**.
3. On the **Cluster Address** page, select **Use an SSL encrypted connection (https://)**.
4. Enter the fully qualified domain name:

   `dc-01.example.com`

5. Click **Next**.

### Step 11 — Select the Server Certificate and Configure the Licensor Certificate

1. On the **Server Certificate** page, select the domain certificate named:

   `RMS`

2. Click **Next**.
3. On the **Licensor Certificate** page, enter the name:

   `DC-01`

4. Click **Next**.

### Step 12 — Register the Service Connection Point and Install AD RMS

1. On the **SCP Registration** page, retain:

   **Register the SCP now**

2. Click **Next**.
3. Review the configuration confirmation page.
4. Click **Install**.
5. Wait for the AD RMS configuration to complete successfully.
6. Click **Close**.

**📸 Screenshot 6 — AD RMS root cluster configuration completed successfully**

![AD RMS root cluster configuration completed](screenshots/Screenshot%20(23).png)

### Step 13 — Open the AD RMS Management Console

1. On `DC-01`, open **Server Manager → Tools → Active Directory Rights Management Services**.
2. When the security message appears, click **Yes**.
3. The initial connection attempt returns an HTTP **401** error.
4. Acknowledge the message and restart `DC-01`.
5. After the server restarts, open **Server Manager → Tools → Active Directory Rights Management Services** again.
6. Confirm that the AD RMS management console connects successfully.

**📸 Screenshot 7 — AD RMS management console connected successfully after restarting DC-01**

![AD RMS management console connected](screenshots/Screenshot%20(29).png)

## 🧪 Planned Client-Side Demonstration — Not Performed

The following is the intended client test scenario. It is included to explain how the configured AD RMS infrastructure would be used, but these steps were not executed because Microsoft Word or Excel was not available on `CLIENT-01`.

### Intended Test — Protect a Word Document as Bob

1. Sign in to `CLIENT-01` as the domain user `bob`.
2. Open Microsoft Word and create a blank document.
3. Save the document in the shared folder using the UNC path:

   `\\DC-01\ADRMS_DOC`

4. Use the supported Office Information Rights Management (IRM) or restricted-access feature to protect the document.
5. Assign the intended rights:
   - `david`: Read-only
   - `zak_admin`: Read and change
   - `brandon`: Do not grant rights
6. Save the protected document.

### Intended Test — Verify David's Read-Only Rights

1. Sign out as `bob` and sign in as `david`.
2. Open the shared folder using:

   `\\DC-01\ADRMS_DOC`

3. Open the protected Word document.
4. Verify that the document can be viewed but editing actions are restricted according to the assigned read-only rights.

### Intended Test — Verify Zak_admin's Read and Change Rights

1. Sign out as `david` and sign in as `zak_admin`.
2. Open the same UNC path:

   `\\DC-01\ADRMS_DOC`

3. Open the protected document.
4. Verify that the document can be viewed and changed according to the rights assigned by the author.

### Intended Test — Verify Brandon Has No Document Rights

1. Sign out as `zak_admin` and sign in as `brandon`.
2. Open the shared folder using:

   `\\DC-01\ADRMS_DOC`

3. Attempt to open the protected document.
4. Verify that Brandon is not granted access to the protected document contents.

> **Verification status:** The four-user document-rights scenario is a planned demonstration, not an observed result. Access to the shared folder and access to protected document contents are separate checks; the exact behavior should be verified after a supported Office client is available and the document is protected with the intended RMS policy.

## 🔎 Verification

### Completed Server-Side Checks

- Confirm that the `ADRMS_DOC` folder was created under `C:\` on DC-01 and shared with Everyone with Full Control at the share level.
- Confirm that the `ADRMS` OU was created in `example.com`.
- Confirm that the four users `bob`, `brandon`, `david`, and `zak_admin` were created in the OU.
- Confirm that `zak_admin` was added to the Enterprise Admins group.
- Confirm that the E-mail field was enabled for all four users and populated using `%username%@example.com`.
- Confirm that the AD CS role services were selected and the CA was configured as an Enterprise Root CA.
- Confirm that the `RMS` domain certificate was created through IIS Manager using the configured subject details.
- Confirm that the AD RMS role was installed on DC-01.
- Confirm that a new AD RMS root cluster was configured using Windows Internal Database.
- Confirm that `zak_admin@example.com` was specified as the AD RMS service account.
- Confirm that Cryptographic Mode 2 and AD RMS centrally managed key storage were retained.
- Confirm that Default Web Site and the HTTPS cluster address `dc-01.example.com` were selected.
- Confirm that the `RMS` server certificate and `DC-01` licensor certificate name were selected.
- Confirm that SCP registration was set to occur during configuration.
- Confirm that the AD RMS configuration completed successfully.
- Confirm that the AD RMS management console connected successfully after restarting DC-01.

### Client-Side Checks Not Yet Performed

- Creating and protecting a Word document as `bob`.
- Verifying read-only access as `david`.
- Verifying read and change access as `zak_admin`.
- Verifying that `brandon` cannot open the protected document contents.

## ⚠️ Important Notes

- The AD RMS server-side deployment was completed on DC-01. The client-side Office demonstration remains untested.
- The initial AD RMS management-console connection returned HTTP 401. After restarting DC-01, the console connected successfully. This documents the observed sequence without assuming an unverified cause for the initial response.
- The AD RMS cluster address configured in this lab is `https://dc-01.example.com`.
- The domain certificate selected during AD RMS configuration was named `RMS`.
- The cluster uses Windows Internal Database and AD RMS centrally managed key storage.
- The cluster key password and account passwords are intentionally excluded from this README.
- Enterprise Admins membership does not automatically grant a user read or change rights to every AD RMS-protected document. The document author must grant the intended usage rights through the supported protection workflow.
- Share permissions, NTFS permissions, and AD RMS usage rights are separate controls. All applicable layers must permit the intended access.
- The Everyone Full Control share setting is limited to this isolated learning environment and should not be copied into a production file-server design without a deliberate security review.

## 🎯 Expected Result

DC-01 hosts a configured AD RMS root cluster using Windows Internal Database, centrally managed cluster key storage, and the HTTPS address `https://dc-01.example.com`. The `RMS` domain certificate is selected for the cluster, the licensor certificate is named `DC-01`, and the Service Connection Point is registered in Active Directory.

The AD RMS management console connects successfully after a server restart. The prepared domain users and shared folder provide the foundation for a document-protection exercise. Once a supported Office client is available, the intended demonstration can assign read-only rights to David, read and change rights to Zak_admin, and no rights to Brandon. Those client-side results remain pending verification.

## 🌍 Real-World Use Case

Organizations handle documents containing financial information, internal plans, customer records, intellectual property, and other confidential data. Ordinary file-share permissions help control who can reach a file server, but they do not by themselves define what an authorized recipient may do with a document after opening it.

AD RMS can apply usage rights to supported content so that document access and permitted actions are tied to the rights granted to each user. For example, an organization may allow a project member to view a confidential document, allow its editor to make changes, and deny access to other recipients—even when the protected file is stored in a shared location.

## 📌 Outcome

Installed and configured the AD RMS server role on DC-01, prepared the ADRMS OU and four domain users, created the `RMS` domain certificate through IIS, and configured a new AD RMS root cluster using Windows Internal Database, centrally managed key storage, HTTPS, and the registered SCP. After restarting DC-01, the AD RMS management console connected successfully.

The planned Word document demonstration describes how Bob would protect a document and assign different usage rights to David, Zak_admin, and Brandon. That client-side demonstration was not performed because Microsoft Word or Excel was unavailable on CLIENT-01; it is therefore recorded as pending rather than as a verified result.

## 🙏 Acknowledgment

This lab is part of my Active Directory homelab learning journey. Thanks for taking the time to review my documentation.

## ✍️ Author's Note

This lab provided practical experience with preparing domain accounts, installing Active Directory Certificate Services, requesting a domain certificate through IIS, and deploying an AD RMS root cluster. It also highlighted the difference between file-server permissions and rights applied directly to protected content.

The Office client demonstration remains a future verification step. Documenting the intended scenario separately keeps the practical record accurate while preserving the purpose of the exercise.

## ✅ Closing

The server-side AD RMS deployment on DC-01 was completed, and the management console was successfully accessed after a restart. The lab establishes the infrastructure for protecting documents with user-specific usage rights. The planned client-side demonstration will remain pending until a supported Microsoft Office application is available on CLIENT-01.
