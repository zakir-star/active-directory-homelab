# Lab 82: Active Directory Federation Services (AD FS)

## 🎯 Objective

Create and publish a custom Web Server certificate template named `ADFS Cert`, enroll the federation server for a certificate containing the required DNS Subject Alternative Names (SANs), install and configure Active Directory Federation Services (AD FS) as the first federation server in a farm, configure a Group Managed Service Account (gMSA), publish the federation service name through DNS, enable the IdP-Initiated Sign-On page, and verify successful domain-user authentication through the AD FS sign-in page.

## 🖥️ Lab Environment

- 🖥️ **Hypervisor:** VMware Workstation
- 🏢 **Operating System:** Windows Server 2022
- 🏢 **Domain Controller / Certification Authority:** `DC-01`
- 🌐 **Active Directory Domain:** `example.com`
- 🖥️ **Federation Server:** `ADFS-01` (domain-joined member server)
- 📜 **Certificate Template:** `ADFS Cert`
- 🔐 **Certificate Common Name:** `DC-01.example.com`
- 🌐 **Federation Service Name:** `adfs.example.com`
- 🏷️ **Federation Service Display Name:** `EXAMPLE ADFS`
- 👤 **Group Managed Service Account:** `MSA_adfssvc`
- 🗄️ **AD FS Database:** Windows Internal Database
- 👤 **Test User:** `user1@example.com`
- 🛠️ **Tools:** Certification Authority, Certificate Templates console, MMC Certificates snap-in, Server Manager, AD FS Management, DNS Manager, Windows PowerShell, and Microsoft Edge

## 📚 Theory — Active Directory Federation Services (AD FS)

### 1. What Is AD FS?

Active Directory Federation Services (AD FS) is a Windows Server role that provides federated identity and access management. It allows an organization to use an existing identity provider, such as Active Directory Domain Services (AD DS), to authenticate users and issue security tokens that supported applications and relying parties can use.

Federation helps separate the process of authenticating a user from the application that the user wants to access. Instead of every application maintaining and validating a separate user password, an application can trust tokens issued by a configured federation service.

### 2. Identity Provider and Relying Party

An **Identity Provider (IdP)** authenticates users and issues claims or security tokens describing the authenticated identity. In this lab, AD FS uses the Active Directory domain as its identity source.

A **Relying Party (RP)** is an application or service that trusts the identity provider to authenticate users and provide the required claims. A relying party uses the token issued by AD FS according to the trust and claim rules configured for that application.

This lab configures the AD FS federation service and verifies its sign-in page. It does not configure a separate relying-party application.

### 3. Federation Service Name and SSL Certificate

The federation service name is the DNS name clients use to reach the AD FS service. It must resolve to the federation server or the appropriate load-balanced federation endpoint.

The SSL certificate protects HTTPS communication with the federation service. Its subject name or Subject Alternative Name (SAN) must contain the DNS names required by the AD FS deployment. A certificate that does not match the name used by clients can cause browser trust or name-mismatch warnings.

In this lab, the certificate was issued from the Enterprise CA on DC-01 using a custom template named `ADFS Cert`. Its Common Name was set to `DC-01.example.com`, and the following DNS names were added as SAN entries:

- `adfs.example.com`
- `dc-01.example.com`
- `certauth.example.com`
- `enterpriseregistration.example.com`

The certificate was enrolled on ADFS-01 and inspected in the Local Computer Personal certificate store before AD FS configuration.

### 4. Certificate Templates and Enrollment

An Enterprise CA uses certificate templates to define the properties and enrollment permissions for certificates. Administrators can duplicate a built-in template and configure the copy for a particular service.

For this exercise, the built-in **Web Server** template was duplicated. The new template was named `ADFS Cert`, its default two-year validity and six-week renewal period were retained, and **Publish certificate in Active Directory** was enabled. The **Authenticated Users** group was granted the **Enroll** permission, and the template was published on the CA so that it became available for enrollment.

### 5. Group Managed Service Account (gMSA)

A Group Managed Service Account is a domain account designed for services that need an automatically managed password. Active Directory manages the password, reducing the need for administrators to maintain and rotate a service account password manually.

AD FS can use a gMSA as its service identity. Before creating and using a gMSA, the domain needs a Key Distribution Services (KDS) root key. In this lab, a KDS root key was created on the domain environment, and the AD FS configuration wizard was then used to create the account `MSA_adfssvc`.

### 6. AD FS Configuration Database

AD FS stores configuration information about the federation service, including its settings and trust configuration. Windows Internal Database (WID) is one supported configuration database option for AD FS deployments.

In this lab, the configuration wizard was set to create a database on the federation server using **Windows Internal Database**. The lab uses a single federation server and does not configure a multi-server farm or a separate SQL Server database.

### 7. DNS Alias and Federation Endpoint

The federation service DNS name provides a stable address for clients and applications. A DNS alias (CNAME) can map the friendly federation name to the host name of the federation server.

In this lab, the alias `adfs.example.com` was created in the `example.com` forward lookup zone and directed to `ADFS-01.example.com`. AD FS endpoints expose service URLs used for federation operations, including sign-in and token issuance.

### 8. IdP-Initiated Sign-On

The Identity Provider-Initiated Sign-On page provides a browser-based page from which a user can start a sign-in flow at the identity provider. The page can be enabled or disabled through AD FS configuration.

In this lab, the setting `EnableIdpInitiatedSignonPage` was initially found to be `False`. It was changed to `True` with the AD FS PowerShell cmdlet, and the resulting sign-in page was opened through the federation service URL.

Enabling this page does not by itself configure a relying-party trust or prove that an external application can consume an AD FS token. The verification in this exercise confirms that the AD FS sign-in page is reachable and that the domain test user can sign in.

## ⚙️ Lab Configuration

### Step 1 — Duplicate the Web Server Certificate Template on DC-01

1. Sign in to `DC-01`.
2. Open **Server Manager → Tools → Certification Authority**.
3. In the Certification Authority console, right-click **Certificate Templates**.
4. Select **Manage** to open the Certificate Templates console.
5. Locate the built-in **Web Server** template.
6. Right-click **Web Server** and select **Duplicate Template**.
7. Open the **General** tab and set the template display name to:

   `ADFS Cert`

8. Leave the validity period at the default **2 years**.
9. Leave the renewal period at the default **6 weeks**.
10. Check **Publish certificate in Active Directory**.
11. Open the **Security** tab.
12. Select **Authenticated Users** and check the **Enroll** permission.
13. Click **Apply**, then **OK** to save the template.

**📸 Screenshot 1 — ADFS Cert template General and Security configuration**

![ADFS Cert template configuration](Screenshots/Screenshot%20(1).png)

### Step 2 — Publish ADFS Cert on the Certification Authority

1. Return to the **Certification Authority** console on DC-01.
2. Right-click **Certificate Templates**.
3. Select **New → Certificate Template to Issue**.
4. In the **Enable Certificate Templates** window, select `ADFS Cert`.
5. Click **OK**.
6. Confirm that `ADFS Cert` appears under **Certificate Templates**.

**📸 Screenshot 2 — ADFS Cert published under Certificate Templates**

![ADFS Cert published on the CA](Screenshots/Screenshot%20(2).png)

### Step 3 — Request ADFS Cert on ADFS-01

1. Sign in to the domain-joined member server `ADFS-01`.
2. Open the Microsoft Management Console by running:

   ```text
   mmc
   ```

3. Select **File → Add/Remove Snap-in**.
4. Select **Certificates**, then click **Add**.
5. Select **Computer account**, then click **Next**.
6. Select **Local computer**, click **Finish**, and then click **OK**.
7. In the console tree, expand **Certificates (Local Computer)**.
8. Right-click **Personal** and select **All Tasks → Request New Certificate**.
9. Read the **Before You Begin** page and click **Next**.
10. In **Select Certificate Enrollment Policy**, leave the available selection and click **Next**.
11. In **Request Certificates**, locate `ADFS Cert`.
12. Click the warning link **More information is required to enroll for this certificate. Click here to configure settings**.

### Step 4 — Configure the Certificate Subject and SAN Entries

1. In **Certificate Properties**, open the **Subject** tab.
2. Under **Subject name**, select **Common name** as the Type.
3. Enter the Value:

   `DC-01.example.com`

4. Click **Add**.
5. Under **Alternative name**, select **DNS** as the Type.
6. Add each of the following DNS values separately, clicking **Add** after each entry:

   - `adfs.example.com`
   - `dc-01.example.com`
   - `certauth.example.com`
   - `enterpriseregistration.example.com`

7. Confirm that all four DNS names appear in the Alternative name list.
8. Click **Apply**, then **OK**.
9. Confirm that the warning notification is no longer displayed.
10. Select the checkbox for `ADFS Cert` and click **Enroll**.
11. Wait for enrollment to finish and confirm that the status is **Succeeded**.
12. Click **Finish**.

**📸 Screenshot 3 — ADFS Cert Subject and Subject Alternative Name entries**

![ADFS certificate Subject and SAN entries](Screenshots/Screenshot%20(3).png)

### Step 5 — Verify the Enrolled Certificate

1. In the Certificates MMC console on ADFS-01, expand **Personal → Certificates**.
2. Locate and double-click `ADFS Cert`.
3. Open the **Details** tab.
4. Scroll down and select **Subject Alternative Name**.
5. Confirm that the four DNS entries are present.

**📸 Screenshot 4 — ADFS Cert installed in the Local Computer Personal store with SAN details**

![ADFS certificate installed and SAN details verified](Screenshots/Screenshot%20(4).png)

### Step 6 — Install the Active Directory Federation Services Role

1. On `ADFS-01`, open **Server Manager**.
2. Select **Manage → Add Roles and Features**.
3. Proceed through the wizard and select **Active Directory Federation Services**.
4. Complete the role installation.
5. When installation finishes, select **Configure the federation service on this server**.

### Step 7 — Configure the First Federation Server in a Farm

1. In the **Active Directory Federation Services Configuration Wizard**, review the Welcome page.
2. Leave **Create the first federation server in a federation server farm** selected.
3. Click **Next**.
4. On **Connect to AD DS**, leave the current user `EXAMPLE\Administrator` selected and click **Next**.
5. On **Specify Service Properties**, select the SSL certificate named `DC-01.example.com`.
6. Confirm that the Federation Service automatically identifies:

   `adfs.example.com`

7. Click **View** to inspect the selected certificate.
8. Open the **Details** tab, select **Subject Alternative Name**, and verify the DNS entries.
9. Close the certificate details.
10. Set the Federation Service Display Name to:

    `EXAMPLE ADFS`

11. Click **Next**.

**📸 Screenshot 5 — AD FS Specify Service Properties showing the SSL certificate and federation service name**

![AD FS service properties](Screenshots/Screenshot%20(5).png)

### Step 8 — Create the KDS Root Key and Configure the gMSA

1. On ADFS-01, open **Windows PowerShell as Administrator**.
2. Run the following command to create the KDS root key with the effective time used in this lab:

   ```powershell
   Add-KdsRootKey -EffectiveTime (Get-Date).AddHours(-10)
   ```

3. Wait for the command to complete successfully.
4. Return to the AD FS Configuration Wizard.
5. Click **Previous**, then click **Next** to revisit **Specify Service Account**.
6. Confirm that **Create a Group Managed Service Account** is now available.
7. Select **Create a Group Managed Service Account**.
8. Enter the Account Name:

   `MSA_adfssvc`

9. Click **Next**.

### Step 9 — Configure the AD FS Database and Complete Setup

1. On **Specify Database**, leave **Create a database on this server using Windows Internal Database** selected.
2. Click **Next**.
3. Review the configuration on **Review Options**.
4. Click **Next** to run the prerequisite checks.
5. Wait for the prerequisite checks to complete successfully.
6. Click **Configure**.
7. Wait for the AD FS configuration to finish.
8. When configuration completes successfully, click **Close**.

**📸 Screenshot 6 — AD FS configuration completion**

![AD FS configuration completed successfully](Screenshots/Screenshot%20(6).png)

### Step 10 — Review AD FS Endpoints

1. Open **Server Manager → Tools → AD FS Management**.
2. Expand **Service**.
3. Select **Endpoints**.
4. Review the listed AD FS endpoints, including the Token Issuance endpoints.

### Step 11 — Create the Federation Service DNS Alias on DC-01

1. Sign in to `DC-01`.
2. Open the Run dialog and enter:

   ```text
   dnsmgmt.msc
   ```

3. In DNS Manager, expand **Forward Lookup Zones**.
4. Right-click the `example.com` zone and select **New Alias (CNAME)**.
5. Enter the Alias name:

   `adfs`

6. Browse to the host record for `ADFS-01.example.com` and select it as the fully qualified domain name (FQDN) for the target host.
7. Create the alias.
8. Confirm that `adfs.example.com` resolves through the alias to `ADFS-01.example.com`.

**📸 Screenshot 7 — adfs.example.com CNAME record in the example.com DNS zone**

![AD FS DNS alias record](Screenshots/Screenshot%20(7).png)

### Step 12 — Enable the IdP-Initiated Sign-On Page

1. Return to `ADFS-01`.
2. Open **Windows PowerShell as Administrator**.
3. Run the following command to inspect the current setting:

   ```powershell
   Get-AdfsProperties | fl EnableIdpInitiatedSignonPage
   ```

4. Confirm that the current value is `False`.
5. Enable the page:

   ```powershell
   Set-AdfsProperties -EnableIdpInitiatedSignonPage $true
   ```

6. Run the inspection command again:

   ```powershell
   Get-AdfsProperties | fl EnableIdpInitiatedSignonPage
   ```

7. Confirm that the value is now `True`.

### Step 13 — Inspect AD FS Endpoint URLs

1. In the same elevated PowerShell session on ADFS-01, run:

   ```powershell
   Get-AdfsEndpoint | fl *fullurl*
   ```

2. Review the endpoint URLs.
3. Copy the federation service sign-in endpoint:

   `https://adfs.example.com/adfs/ls/`

4. Open Microsoft Edge and paste the URL.
5. Select the suggested IdP-Initiated Sign-On page URL:

   `https://adfs.example.com/adfs/ls/idpinitiatedsignonpage.aspx`

### Step 14 — Verify User Sign-In Through AD FS

1. Confirm that the AD FS sign-in page opens and displays the federation service name **EXAMPLE ADFS**.
2. Enter the domain user name:

   `user1@example.com`

3. Enter the password for the lab test account.
4. Click **Sign in**.
5. Confirm that the user is successfully authenticated through the AD FS sign-in page.

**📸 Screenshot 8 — EXAMPLE ADFS IdP-Initiated Sign-On page**

![EXAMPLE ADFS sign-in page](Screenshots/Screenshot%20(8).png)

**📸 Screenshot 9 — Successful sign-in using user1@example.com**

![Successful AD FS authentication for user1](Screenshots/Screenshot%20(9).png)

## 🔎 Verification

- Confirm that the built-in Web Server template was duplicated and named `ADFS Cert`.
- Confirm that the template retained its default two-year validity and six-week renewal period.
- Confirm that **Publish certificate in Active Directory** was enabled.
- Confirm that **Authenticated Users** was granted the **Enroll** permission.
- Confirm that `ADFS Cert` was published under **Certificate Templates** on DC-01.
- Confirm that the certificate was enrolled successfully on ADFS-01 in the **Local Computer → Personal → Certificates** store.
- Confirm that the certificate Common Name is `DC-01.example.com` and that its SAN contains all four DNS entries.
- Confirm that the AD FS role was installed on ADFS-01.
- Confirm that the first federation server in a federation server farm was configured.
- Confirm that the selected SSL certificate was inspected and its SAN entries were verified in the configuration wizard.
- Confirm that the Federation Service Display Name is `EXAMPLE ADFS`.
- Confirm that the KDS root key command completed successfully.
- Confirm that the gMSA account name was set to `MSA_adfssvc`.
- Confirm that Windows Internal Database was selected and the configuration wizard completed successfully.
- Confirm that AD FS endpoints were visible in AD FS Management.
- Confirm that the `adfs.example.com` DNS alias points to `ADFS-01.example.com`.
- Confirm that `EnableIdpInitiatedSignonPage` changed from `False` to `True`.
- Confirm that the AD FS sign-in page opened through the federation service URL.
- Confirm that `user1@example.com` successfully signed in.

## ⚠️ Important Notes

- The certificate was issued by the Enterprise CA configured on DC-01 in the earlier AD CS labs.
- The certificate's Common Name and SAN entries are documented exactly as configured in this exercise.
- The certificate was enrolled in the **Local Computer** certificate store on ADFS-01, not the Current User store.
- The KDS root key command used the `-10` hour effective-time offset exactly as performed in this isolated lab. In production, follow Microsoft's KDS root-key deployment guidance and allow for appropriate replication and readiness before relying on a gMSA across domain controllers.
- The wizard was configured to create the first federation server in a farm. This lab does not configure a second federation server, a load balancer, or a separate SQL Server database.
- The DNS alias is `adfs.example.com` and its target is `ADFS-01.example.com`.
- Enabling the IdP-Initiated Sign-On page makes the page available; it does not create a relying-party trust or configure an application to consume AD FS tokens.
- The successful sign-in verifies access to the AD FS sign-in page and authentication of the domain test user in this lab. It is not an end-to-end test of a separate federated application.
- This is an isolated learning environment. Production AD FS deployments require careful planning of certificates, service accounts, DNS, network access, federation trusts, availability, and security.

## 🎯 Expected Result

The Enterprise CA on DC-01 has the custom `ADFS Cert` template published. ADFS-01 has successfully enrolled the certificate with the configured Common Name and DNS SAN entries, and the AD FS role is configured as the first federation server in a farm using the `MSA_adfssvc` gMSA and Windows Internal Database.

The `adfs.example.com` DNS alias resolves to ADFS-01, the IdP-Initiated Sign-On page is enabled, and the browser can open the **EXAMPLE ADFS** sign-in page. The domain test user `user1@example.com` successfully signs in.

## 🌍 Real-World Use Case

Organizations use AD FS to provide federated authentication for applications and services that trust an organization's identity provider. This allows users to authenticate with their organizational identity while accessing supported applications without each application independently managing the user's password.

For example, an organization may use AD FS to connect its on-premises Active Directory identities to an internal or partner application. The federation service authenticates the user and issues a security token containing claims that the relying-party application is configured to trust.

## 📌 Outcome

Created and published the custom `ADFS Cert` certificate template on DC-01, enrolled the certificate on ADFS-01 with the required Common Name and DNS SAN entries, and installed and configured the AD FS role. Created the KDS root key, configured the `MSA_adfssvc` gMSA, selected Windows Internal Database, created the `adfs.example.com` DNS alias, and enabled the IdP-Initiated Sign-On page. Successfully opened the **EXAMPLE ADFS** sign-in page and authenticated `user1@example.com`.

## 🙏 Acknowledgment

This lab is part of my Active Directory homelab learning journey. Thanks for taking the time to review my documentation.

## ✍️ Author's Note

This lab brought together Active Directory Certificate Services, DNS, Group Managed Service Accounts, and Active Directory Federation Services. Issuing a certificate with the required DNS names, configuring the federation service, and verifying a real domain-user sign-in helped demonstrate how these Windows Server components work together to provide federated identity services.

## ✅ Closing

The AD FS configuration was completed successfully on ADFS-01. The federation service certificate, gMSA, Windows Internal Database, DNS alias, and IdP-Initiated Sign-On page were configured, and successful authentication was verified using `user1@example.com`.
