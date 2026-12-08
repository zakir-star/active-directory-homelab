# Lab 78: Active Directory Certificate Services (AD CS) — CA Installation and Computer Certificate Enrollment

## 🎯 Objective

Install and configure Active Directory Certificate Services (AD CS) on DC-01, establish an Enterprise Root Certification Authority, configure the available certificate enrollment web services, and use Group Policy to request a computer certificate automatically for the domain-joined CLIENT-01. Verify the certificate on the client and confirm its issuance in the Certification Authority console.

## 🖥️ Lab Environment

- 🖥️ **Hypervisor:** VMware Workstation
- 🏢 **Operating System:** Windows Server 2022
- 🏢 **Domain Controller / Certification Authority:** `DC-01`
- 🌐 **Active Directory Domain:** `example.com`
- 🖥️ **Certification Authority Name:** `example-DC-01-CA`
- 💻 **Domain-Joined Client:** `CLIENT-01`
- 👤 **Configuration Account:** `EXAMPLE\Administrator`
- 🛠️ **Tools:** Server Manager, AD CS Configuration Wizard, Certification Authority console, Group Policy Management, Command Prompt, MMC, and Certificates snap-in
- 🔐 **CA Type:** Enterprise Root CA
- 🔑 **Cryptographic Provider Settings:** Default — SHA-256, 2048-bit key
- 📅 **CA Certificate Validity:** 5 years
- 📜 **Certificate Template Used:** Computer
- 🗂️ **Group Policy Object:** `Computer Cert GPO`

## 📚 Theory — Active Directory Certificate Services (AD CS)

### 1. What Is Active Directory Certificate Services?

Active Directory Certificate Services (AD CS) is a Windows Server role that provides a Public Key Infrastructure (PKI) for issuing and managing digital certificates. Certificates are used to establish identity, support authentication, protect communications, and provide trust between users, computers, and services.

A certificate binds an identity—such as a computer name or user account—to a public key. It is issued and digitally signed by a trusted Certification Authority (CA).

### 2. What Is a Certification Authority?

A Certification Authority is responsible for issuing, managing, renewing, and revoking digital certificates.

A CA validates certificate requests according to its configured policies and certificate templates. When a request is approved, the CA issues a signed certificate that can be trusted by systems that trust the CA certificate.

In this lab, DC-01 is configured as the Enterprise Root CA named `example-DC-01-CA`.

### 3. Enterprise CA and Standalone CA

AD CS supports two common CA deployment types:

- **Enterprise CA:** Integrated with Active Directory Domain Services. It uses AD DS for certificate templates and supports domain-based enrollment methods, including Group Policy auto-enrollment.
- **Standalone CA:** Does not require Active Directory integration for its CA database and does not use enterprise certificate templates in the same way. It is commonly used when requests require manual handling or when the CA is not integrated with a domain.

This lab uses an Enterprise CA because the computer certificate is requested by a domain-joined client through Group Policy.

### 4. Root CA and Subordinate CA

A Root CA is the top-level authority in a PKI hierarchy. Its certificate is self-signed, and it establishes the trust anchor for the CA hierarchy.

A Subordinate CA receives its CA certificate from another CA, normally a Root CA, and can issue certificates under the authority delegated to it.

This lab creates a new Root CA on DC-01. It is a single-tier CA setup for the isolated homelab.

### 5. Public and Private Keys

Public-key cryptography uses a mathematically related key pair:

- **Private key:** Kept secret by its owner and used for operations such as signing or proving possession of an identity.
- **Public key:** Included in the certificate and shared with parties that need to validate signatures or establish protected communication.

The CA uses its private key to sign issued certificates. In this lab, the default cryptographic settings were retained: SHA-256 with a 2048-bit key.

### 6. Certificate Templates

Certificate templates define the settings and intended use of certificates issued by an Enterprise CA. A template can specify the certificate subject, permitted purposes, cryptographic requirements, validity settings, and which users or computers can enroll.

Common template examples include:

- **Computer:** Used to issue certificates to domain computers.
- **User:** Used to issue certificates to domain users.
- **Web Server:** Used by web servers to identify themselves and support TLS/HTTPS.
- **Domain Controller:** Used for certificate purposes associated with domain controllers.

This lab uses the Computer template to request a certificate for CLIENT-01. User and IIS certificate enrollment are covered in subsequent labs.

### 7. Certificate Enrollment Methods

Certificate enrollment is the process through which a user, computer, or service requests and receives a certificate.

Common AD CS enrollment methods include:

- **Manual enrollment:** An administrator or requester submits a certificate request through an enrollment interface or management tool.
- **Group Policy auto-enrollment:** Domain computers or users automatically request and renew certificates when the relevant policy and permissions are configured.
- **Web enrollment:** A browser-based interface that allows supported certificate requests and certificate-management tasks.
- **Certificate Enrollment Web Service (CES):** Provides a web service for certificate enrollment requests.
- **Certificate Enrollment Policy Web Service (CEP):** Provides certificate enrollment policy information to clients.

The CES and CEP role services were configured separately after the initial CA configuration in this lab.

### 8. Certificate Auto-Enrollment Through Group Policy

Group Policy can configure domain computers and users to automatically enroll for certificates when they meet the requirements of an available certificate template.

For computer auto-enrollment, the policy is located at:

```text
Computer Configuration
  └── Windows Settings
      └── Security Settings
          └── Public Key Policies
              └── Certificate Services - Client - Auto-Enrollment
```

Enabling the policy and selecting the renewal and update options allows eligible computers to enroll for applicable certificates and maintain them through the domain policy process.

In this lab, the `Computer Cert GPO` enables auto-enrollment and an Automatic Certificate Request is configured with the Computer template.

### 9. Certificate Enrollment Web Services

AD CS includes web-based enrollment components that support certificate enrollment and policy retrieval:

| Role service | Purpose |
|---|---|
| Certification Authority | Issues and manages certificates |
| Certification Authority Web Enrollment | Provides a browser-based interface for certificate requests and related tasks |
| Certificate Enrollment Web Service (CES) | Processes certificate enrollment requests through a web service |
| Certificate Enrollment Policy Web Service (CEP) | Provides enrollment policy information to clients |

During the first configuration pass, the CA and Certification Authority Web Enrollment were configured. CES and CEP were configured in a second pass after the initial CA setup. The initial attempt to select CES during the first pass produced an error, so the configuration was completed in separate stages.

### 10. Why Computer Certificates Matter

A computer certificate can provide a machine identity that services and other systems can validate. Depending on the certificate template and its configured purposes, computer certificates can support scenarios such as machine authentication, secure network access, and certificate-based service communication.

A certificate is only suitable for a particular use when its subject, extensions, key usage, trust chain, and enrollment permissions meet that use's requirements.

## ⚙️ Lab Configuration

### Step 1 — Install the AD CS Role Services on DC-01

1. Sign in to `DC-01` using the domain administrator account.
2. Open **Server Manager → Manage → Add Roles and Features**.
3. Continue to the **Server Roles** page.
4. Select **Active Directory Certificate Services**.
5. In the AD CS role services selection, initially select:
   - **Certification Authority**
   - **Certificate Enrollment Policy Web Service**
   - **Certificate Enrollment Web Service**
   - **Certification Authority Web Enrollment**
6. Continue through the wizard and complete the role installation.
7. When installation finishes, select **Configure Active Directory Certificate Services on the destination server**.

**📸 Screenshot 1 — AD CS role services selected for installation on DC-01**

![AD CS role services selected for installation on DC-01](screenshots/Screenshot%20(1).png)

### Step 2 — Configure the Enterprise Root Certification Authority

1. In the AD CS Configuration wizard, leave the credentials as `EXAMPLE\Administrator`.
2. On the **Role Services** page, select:
   - **Certification Authority**
   - **Certification Authority Web Enrollment**
3. When attempting to select **Certificate Enrollment Web Service** during this first configuration pass, an error appeared. Leave CES and CEP for the separate configuration pass.
4. Click **Next**.
5. Under **Setup Type**, select **Enterprise CA**.
6. Under **CA Type**, select **Root CA**.
7. Under **Private Key**, leave **Create a new private key** selected.
8. Under **Cryptography**, retain the default settings:
   - Cryptographic provider settings: Default
   - Hash algorithm: SHA256
   - Key length: 2048
9. Under **CA Name**, retain the default CA name:
   - `example-DC-01-CA`
10. Under **Validity Period**, retain the default value of **5 years**.
11. Retain the default certificate database and database log locations.
12. Review the confirmation page and click **Configure**.
13. Wait for the configuration of the Certification Authority and Certification Authority Web Enrollment to complete.
14. Click **Close**.
15. When prompted to configure additional role services, click **Yes** to reopen the AD CS Configuration wizard.

**📸 Screenshot 2 — Enterprise Root CA configuration summary on DC-01**

![Enterprise Root CA configuration summary on DC-01](screenshots/Screenshot%20(2).png)

### Step 3 — Configure CES and CEP Separately

1. In the reopened AD CS Configuration wizard, leave the credentials as `EXAMPLE\Administrator`.
2. On the **Role Services** page, select:
   - **Certificate Enrollment Web Service**
   - **Certificate Enrollment Policy Web Service**
3. Under **CA for CES**, confirm the automatically selected target CA:
   - `DC-01.example.com\example-DC-01-CA`
4. Under **Select the type of Authentication**, retain **Windows integrated authentication**.
5. Under **Specify Service Account**, select **Use the built-in application pool identity**.
6. On the next authentication selection page, retain **Windows integrated authentication**.
7. Under **Specify a Server Authentication Certificate**, retain the already-selected SSL certificate.
8. Review the confirmation page.
9. Click **Configure** and wait for the configuration to complete.
10. Click **Close**.

**📸 Screenshot 3 — CES and CEP role services configured on DC-01**

![CES and CEP role services configured on DC-01](screenshots/Screenshot%20(3).png)

### Step 4 — Verify the Certification Authority

1. Open **Server Manager → Tools → Certification Authority**.
2. Expand the CA server in the Certification Authority console.
3. Confirm that **Certificate Templates** is present.
4. Select **Issued Certificates**.
5. Refresh the view and confirm that no client certificate has been issued yet at this stage.

This provides the initial CA state before configuring computer certificate enrollment.

**📸 Screenshot 4 — Certification Authority console showing Certificate Templates and no issued client certificates initially**

![Certification Authority console showing Certificate Templates and no issued client certificates initially](screenshots/Screenshot%20(4).png)

### Step 5 — Create and Link the Computer Cert GPO

1. Open **Server Manager → Tools → Group Policy Management**.
2. Expand the forest and the `example.com` domain.
3. Right-click the domain and select **Create a GPO in this domain, and Link it here**.
4. Name the new Group Policy Object:

   `Computer Cert GPO`

5. Right-click the newly created GPO and select **Edit**.
6. Navigate to:

   ```text
   Computer Configuration
     → Windows Settings
       → Security Settings
         → Public Key Policies
   ```

7. Select **Public Key Policies**.
8. In the right-hand pane, double-click **Certificate Services - Client - Auto-Enrollment**.
9. Set **Configuration Model** to **Enabled**.
10. Check the following options:
    - **Renew expired certificates, update pending certificates, and remove revoked certificates**
    - **Update certificates that use certificate templates**
11. Click **Apply**, then **OK**.

**📸 Screenshot 5 — Computer Cert GPO with Certificate Services Client Auto-Enrollment enabled**

![Computer Cert GPO with Certificate Services Client Auto-Enrollment enabled](screenshots/Screenshot%20(5).png)

### Step 6 — Create an Automatic Certificate Request Using the Computer Template

1. In the same GPO editor, remain under **Computer Configuration → Windows Settings → Security Settings → Public Key Policies**.
2. Right-click **Public Key Policies**.
3. Select **New → Automatic Certificate Request**.
4. When the Automatic Certificate Request Setup Wizard opens, click **Next**.
5. Select the **Computer** certificate template.
6. Click **Next**, then **Finish**.
7. Return to the Public Key Policies view.
8. Confirm that the Automatic Certificate Request entry is present in the right-hand pane.

**📸 Screenshot 6 — Automatic Certificate Request configured with the Computer template**

![Automatic Certificate Request configured with the Computer template](screenshots/Screenshot%20(6).png)

### Step 7 — Update Group Policy on DC-01 and CLIENT-01

1. On DC-01, open **Command Prompt**.
2. Run the following command:

   ```cmd
   gpupdate /force
   ```

3. Wait for the Group Policy update to complete.
4. Sign in to `CLIENT-01` using the Administrator account.
5. Open **Command Prompt** on CLIENT-01.
6. Run the same command:

   ```cmd
   gpupdate /force
   ```

7. Wait for the policy update to complete.

### Step 8 — Verify the Computer Certificate on CLIENT-01

1. On CLIENT-01, open the Run dialog and enter:

   ```text
   mmc
   ```

2. In the MMC console, select **File → Add/Remove Snap-in**.
3. Select **Certificates** and click **Add**.
4. Select **Computer account** as the snap-in type.
5. Click **Next**.
6. Leave **Local computer** selected.
7. Click **Finish**, then **OK**.
8. In the Console Root, expand **Certificates (Local Computer)**.
9. Expand **Personal** and select **Certificates**.
10. Confirm that a computer certificate is present.
11. Double-click the certificate and verify the displayed identity details:
    - **Issued to:** `CLIENT-01.example.com`
    - **Issued by:** `example-DC-01-CA`

**📸 Screenshot 7 — CLIENT-01 computer certificate showing the issued-to and issued-by details**

![CLIENT-01 computer certificate showing the issued-to and issued-by details](screenshots/Screenshot%20(7).png)

### Step 9 — Verify Certificate Issuance on DC-01

1. Return to DC-01.
2. Open **Server Manager → Tools → Certification Authority**.
3. Expand the CA and select **Issued Certificates**.
4. Refresh the view.
5. Confirm that the certificate issued to `CLIENT-01.example.com` appears in the list.

This final check confirms that the CA issued the computer certificate requested by CLIENT-01.

## 🔎 Verification

- Confirm that AD CS was installed on DC-01.
- Confirm that DC-01 was configured as an Enterprise Root CA.
- Confirm that the CA name is `example-DC-01-CA`.
- Confirm that the CA uses the default SHA-256 hash algorithm and 2048-bit key length.
- Confirm that the CA validity period is five years.
- Confirm that Certification Authority and Certification Authority Web Enrollment were configured in the first configuration pass.
- Confirm that Certificate Enrollment Web Service and Certificate Enrollment Policy Web Service were configured in the second pass.
- Confirm that the `Computer Cert GPO` was created and linked at the `example.com` domain.
- Confirm that Certificate Services Client Auto-Enrollment is enabled in the GPO.
- Confirm that the Automatic Certificate Request uses the Computer template.
- Confirm that Group Policy was refreshed on both DC-01 and CLIENT-01 using `gpupdate /force`.
- Confirm that the certificate appears under **Certificates (Local Computer) → Personal → Certificates** on CLIENT-01.
- Confirm that the certificate identifies `CLIENT-01.example.com` as the subject and `example-DC-01-CA` as the issuer.
- Confirm that the issued certificate appears in the CA's **Issued Certificates** list on DC-01.

## ⚠️ Important Notes

- The AD CS Configuration wizard initially displayed an error when CES was selected during the first configuration pass. The CA and Certification Authority Web Enrollment were configured first; CES and CEP were configured afterward in a separate pass.
- The CA was configured as an Enterprise Root CA. This is a single-tier CA arrangement for this homelab, not a recommendation for a production PKI design.
- The default cryptographic settings, CA name, certificate validity period, and database locations were retained during configuration.
- The GPO was named `Computer Cert GPO` and linked at the `example.com` domain.
- The certificate verified in this lab was issued to the computer account identity `CLIENT-01.example.com`, not to the interactive Administrator user.
- The certificate template and enrollment permissions determine which certificate requests a computer can successfully obtain. A certificate should only be used for purposes permitted by its configured extensions and policy.
- The CES and CEP role services were configured, but this lab's successful computer certificate enrollment was verified through the domain Group Policy and Computer template workflow.
- User certificate enrollment and IIS HTTPS certificate configuration are separate exercises in the next labs.

## 🎯 Expected Result

DC-01 is configured as the Enterprise Root Certification Authority named `example-DC-01-CA`. The Computer Cert GPO enables computer certificate auto-enrollment and includes an Automatic Certificate Request using the Computer template. After Group Policy is refreshed, CLIENT-01 receives a computer certificate. The certificate is visible in the Local Computer Personal certificate store, and the CA confirms its issuance under Issued Certificates.

## 🌍 Real-World Use Case

Organizations use AD CS to provide trusted digital identities to domain computers, users, and services. Computer certificates can be used in environments that require certificate-based machine authentication, secure communication, or device identity validation.

For example, an organization can configure domain-joined computers to enroll automatically through Group Policy rather than requiring an administrator to request each certificate manually. Centralized certificate templates and auto-enrollment policies help standardize certificate deployment and renewal across the domain.

A production PKI should use a carefully planned CA hierarchy, secure private-key protection, appropriate certificate templates and enrollment permissions, revocation planning, monitoring, and tested backup and recovery procedures.

## 📌 Outcome

Installed Active Directory Certificate Services on DC-01 and configured it as an Enterprise Root CA named `example-DC-01-CA`. Configured Certification Authority and Certification Authority Web Enrollment first, then completed the separate configuration of Certificate Enrollment Web Service and Certificate Enrollment Policy Web Service.

Created and linked the `Computer Cert GPO` at the `example.com` domain, enabled Certificate Services Client Auto-Enrollment, and configured an Automatic Certificate Request using the Computer template. Refreshed Group Policy on DC-01 and CLIENT-01, then verified the certificate issued to `CLIENT-01.example.com` in the Local Computer Personal certificate store. Finally, refreshed Issued Certificates on DC-01 and confirmed that the client certificate had been issued by `example-DC-01-CA`.

## 🙏 Acknowledgment

This lab is part of my Active Directory and Windows Server homelab learning journey. Thanks for taking the time to review my documentation.

## ✍️ Author's Note

This lab provided practical experience with configuring an Enterprise Root Certification Authority and deploying a computer certificate through Group Policy. Configuring CES and CEP separately after the initial CA setup also provided an opportunity to work through the AD CS role-service configuration sequence.

Verifying the certificate from both sides—the Local Computer certificate store on CLIENT-01 and the Issued Certificates list on DC-01—helped confirm that the enrollment process completed successfully.

## ✅ Closing

The AD CS installation and computer certificate enrollment exercise was completed successfully. DC-01 is operating as the lab's Enterprise Root CA, and CLIENT-01 received and verified its computer certificate through the configured Group Policy enrollment process.

**Lab 78 Completed — Mission Accomplished!**
