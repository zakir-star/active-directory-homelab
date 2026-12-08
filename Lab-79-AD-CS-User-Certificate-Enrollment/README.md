# Lab 79: Active Directory Certificate Services (AD CS) — User Certificate Enrollment

## 🎯 Objective

Create a custom user certificate template by duplicating the built-in User template, configure enrollment permissions for the `IT_Users-Group`, publish the template on the Enterprise Certification Authority, and use a user-based Group Policy Object to enable certificate auto-enrollment. Verify the issued certificate in the current user's Personal certificate store on CLIENT-01 and confirm issuance on DC-01.

## 🖥️ Lab Environment

- 🖥️ **Hypervisor:** VMware Workstation
- 🏢 **Operating System:** Windows Server 2022
- 🏢 **Domain Controller / Certification Authority:** `DC-01`
- 🌐 **Active Directory Domain:** `example.com`
- 🖥️ **Certification Authority Name:** `example-DC-01-CA`
- 💻 **Domain-Joined Client:** `CLIENT-01`
- 👤 **Test User:** `user02`
- 👥 **Security Group:** `IT_Users-Group`
- 🗂️ **Organizational Unit:** `IT`
- 📜 **Certificate Template:** `user-Cert`
- 🗂️ **Group Policy Object:** `User-Cert GPO`
- 🔑 **Minimum Key Size:** 4096 bits
- 🛠️ **Tools:** Certification Authority, Certificate Templates console, Group Policy Management, Command Prompt, MMC, and Certificates snap-in

## 📚 Theory — User Certificate Enrollment with AD CS

### 1. What Is a User Certificate?

A user certificate is a digital certificate issued to identify a user or associate that user's identity with a public key. It is signed by a trusted Certification Authority (CA) and can be used by supported applications and authentication systems for certificate-based identity and security.

The certificate contains information such as the subject, public key, validity period, issuer, and extensions that define permitted uses. The actual use of a certificate depends on its configured extensions, key usage, trust chain, and application requirements.

### 2. Certificate Templates

In an Enterprise CA environment, certificate templates define how certificates are issued. A template can specify certificate properties, cryptographic requirements, subject-name settings, intended purposes, and which security principals are allowed to read, enroll, or auto-enroll.

Windows provides built-in templates, including the User, Computer, and Web Server templates. Administrators can duplicate an existing template and customize the copy rather than changing the built-in template directly.

In this lab, the built-in **User** template was duplicated and the new template was named `user-Cert`.

### 3. Read, Enroll, and Autoenroll Permissions

Certificate template security permissions determine which users or groups can access and request certificates:

- **Read:** Allows the security principal to read the template.
- **Enroll:** Allows the security principal to request a certificate based on the template.
- **Autoenroll:** Allows an eligible user or computer to enroll automatically when the required policy is applied.

The template in this lab grants these three permissions to `IT_Users-Group`. The Domain Users entry was configured with all checkboxes cleared so that the broad Domain Users group was not granted template permissions through that entry.

### 4. User Certificate Auto-Enrollment Through Group Policy

Group Policy can enable certificate auto-enrollment for users in a targeted domain scope. The user policy setting is located at:

```text
User Configuration
  └── Policies
      └── Windows Settings
          └── Security Settings
              └── Public Key Policies
                  └── Certificate Services Client - Auto-Enrollment
```

When auto-enrollment is enabled, a user who has the required template permissions and receives the applicable policy can automatically request eligible certificates. The CA must also have the certificate template published.

### 5. Certificate Key Size

The key size specifies the length, in bits, of the cryptographic key associated with the certificate. The selected key size affects security characteristics and compatibility with the systems and applications that use the certificate.

For this lab, the minimum key size in the duplicated template was set to **4096 bits**. The setting is documented as the lab configuration; production environments should select cryptographic settings according to current organizational policy, compatibility requirements, and security guidance.

### 6. User Certificate Store

Certificates issued to a user are commonly stored in that user's certificate store. In the Certificates MMC snap-in, the **Current User** scope contains a Personal store where user certificates can be inspected.

This differs from the **Local Computer** certificate store used to inspect certificates issued to the computer account. In this lab, the certificate was verified under **Certificates - Current User → Personal → Certificates** after signing in to CLIENT-01 as `user02`.

## ⚙️ Lab Configuration

### Step 1 — Open Certificate Templates on DC-01

1. Sign in to `DC-01`.
2. Open **Server Manager → Tools → Certification Authority**.
3. In the Certification Authority console, right-click **Certificate Templates**.
4. Select **Manage** to open the Certificate Templates console.
5. Locate the built-in **User** template.

**📸 Screenshot 1 — Certificate Templates console showing the built-in User template**

![Certificate Templates console showing the built-in User template](screenshots/Screenshot%20(1).png)

### Step 2 — Duplicate and Configure the user-Cert Template

1. Right-click the **User** template and select **Duplicate Template**.
2. Leave the compatibility settings at their default values.
3. Open the **General** tab and enter the template display name:

   `user-Cert`

4. Leave the **Extensions** settings at their defaults.
5. Open the **Security** tab and click **Add**.
6. Select `IT_Users-Group` and click **OK**.
7. Grant `IT_Users-Group` the following permissions:
   - **Read**
   - **Enroll**
   - **Autoenroll**
8. Select **Domain Users** and clear all permission checkboxes for that entry.
9. Open the **Subject Name** tab and clear:
   - **Include e-mail name in subject name**
   - **E-mail name**
10. Open the **Cryptography** tab and set **Minimum key size** to `4096`.
11. Click **Apply**, then **OK** to save the duplicated template.

**📸 Screenshot 2 — user-Cert template security permissions for IT_Users-Group**

![user-Cert template security permissions for IT_Users-Group](screenshots/Screenshot%20(2).png)

**📸 Screenshot 3 — user-Cert template subject-name and 4096-bit cryptography settings**

![user-Cert template subject-name and 4096-bit cryptography settings](screenshots/Screenshot%20(3).png)

### Step 3 — Publish user-Cert on the Certification Authority

1. Return to the **Certification Authority** console on DC-01.
2. Right-click **Certificate Templates**.
3. Select **New → Certificate Template to Issue**.
4. Select `user-Cert` from the available templates.
5. Click **OK**.
6. Confirm that `user-Cert` now appears under **Certificate Templates**.

**📸 Screenshot 4 — user-Cert published under Certificate Templates on DC-01**

![user-Cert published under Certificate Templates on DC-01](screenshots/Screenshot%20(4).png)

### Step 4 — Create the User-Cert GPO under the IT OU

1. Open **Server Manager → Tools → Group Policy Management**.
2. Expand the `example.com` domain and locate the **IT** OU.
3. Right-click the **IT** OU and create a new GPO.
4. Name the GPO:

   `User-Cert GPO`

5. Right-click **User-Cert GPO** and select **Edit**.
6. Navigate to:

   ```text
   User Configuration
     → Policies
       → Windows Settings
         → Security Settings
           → Public Key Policies
   ```

7. Double-click **Certificate Services Client - Auto-Enrollment**.
8. Set **Configuration Model** to **Enabled**.
9. Check the following options:
   - **Renew expired certificates**
   - **Update certificates that use certificate templates**
10. Click **Apply**, then **OK**.

**📸 Screenshot 5 — User-Cert GPO with user certificate auto-enrollment enabled**

![User-Cert GPO with user certificate auto-enrollment enabled](screenshots/Screenshot%20(5).png)

### Step 5 — Update Group Policy on DC-01 and CLIENT-01

1. On DC-01, open Command Prompt.
2. Run:

   ```cmd
   gpupdate /force
   ```

3. Wait for the policy update to complete.
4. Move to `CLIENT-01` and sign in as `user02`, who is a member of `IT_Users-Group`.
5. Open Command Prompt and run:

   ```cmd
   gpupdate /force
   ```

6. Wait for the user policy update to complete.

### Step 6 — Verify the User Certificate on CLIENT-01

1. While signed in as `user02` on CLIENT-01, open Command Prompt or the Run dialog and enter:

   ```text
   mmc
   ```

2. In the MMC console, select **File → Add/Remove Snap-in**.
3. Select **Certificates**, then click **Add**.
4. Select **My user account** and click **Finish**.
5. Click **OK** to return to the console.
6. Expand **Certificates - Current User**.
7. Expand **Personal** and select **Certificates**.
8. Locate the newly issued certificate and verify its details:
   - **Issued to:** `IT_user02`
   - **Issued by:** `example-DC-01-CA`
   - **Validity:** Confirm the certificate's displayed validity period.

**📸 Screenshot 6 — user02 certificate in the Current User Personal certificate store**

![user02 certificate in the Current User Personal certificate store](screenshots/Screenshot%20(6).png)

### Step 7 — Verify Certificate Issuance on DC-01

1. Return to DC-01.
2. Open **Server Manager → Tools → Certification Authority**.
3. Expand the CA and select **Issued Certificates**.
4. Locate the certificate issued through the `user-Cert` template.
5. Confirm that the user certificate appears in the issued-certificate list.

**📸 Screenshot 7 — Issued Certificates list showing the user-Cert certificate on DC-01**

![Issued Certificates list showing the user-Cert certificate on DC-01](screenshots/Screenshot%20(7).png)

## 🔎 Verification

- Confirm that the built-in User template was duplicated and the new template was named `user-Cert`.
- Confirm that compatibility settings and Extensions were left at their defaults.
- Confirm that `IT_Users-Group` has Read, Enroll, and Autoenroll permissions on the template.
- Confirm that all permission checkboxes for the Domain Users entry were cleared.
- Confirm that the two email-related Subject Name options were unchecked.
- Confirm that the minimum key size was set to 4096 bits.
- Confirm that `user-Cert` was published under Certificate Templates on DC-01.
- Confirm that `User-Cert GPO` was created under the IT OU.
- Confirm that user Certificate Services Client Auto-Enrollment was enabled and the two selected options were checked.
- Confirm that `gpupdate /force` was run on DC-01 and CLIENT-01.
- Confirm that the certificate appears under **Certificates - Current User → Personal → Certificates** for `user02`.
- Confirm that the certificate shows **Issued to** `IT_user02` and **Issued by** `example-DC-01-CA`.
- Confirm that the issued certificate appears in the CA's **Issued Certificates** list on DC-01.

## ⚠️ Important Notes

- The built-in User template was duplicated; the original template was not modified.
- Compatibility settings and Extensions were retained at their defaults.
- The template grants Read, Enroll, and Autoenroll to `IT_Users-Group`; all permission checkboxes were cleared for the Domain Users entry.
- The Subject Name settings **Include e-mail name in subject name** and **E-mail name** were unchecked.
- The minimum key size was configured as 4096 bits.
- The GPO was created under the **IT OU** and uses **User Configuration**, not Computer Configuration.
- The client-side certificate was inspected in the **Current User** store because the certificate was issued to the signed-in user.
- The certificate was verified on CLIENT-01 and its issuance was confirmed on DC-01.
- This lab documents the settings used in the isolated homelab. Certificate cryptography and template permissions in production should follow organizational security and compatibility requirements.

## 🎯 Expected Result

The Enterprise CA on DC-01 has the custom `user-Cert` template published. The template grants the required Read, Enroll, and Autoenroll permissions to `IT_Users-Group`, and the `User-Cert GPO` enables user certificate auto-enrollment for the IT OU. After Group Policy is refreshed, the eligible user `user02` receives a certificate on CLIENT-01. The certificate is visible in the Current User Personal store and is listed under Issued Certificates on DC-01.

## 🌍 Real-World Use Case

Organizations use user certificates to provide digital identities for employees and to support certificate-based authentication and secure access to applications and services. By combining certificate templates, security-group permissions, and Group Policy auto-enrollment, administrators can issue certificates to an intended group of users without manually processing every eligible user's request.

## 📌 Outcome

Created the custom `user-Cert` certificate template by duplicating the built-in User template, configured Read, Enroll, and Autoenroll permissions for `IT_Users-Group`, and published the template on the Enterprise CA. Created the `User-Cert GPO` under the IT OU and enabled user certificate auto-enrollment. Successfully verified the certificate issued to `IT_user02` in the Current User Personal certificate store on CLIENT-01 and confirmed its issuance in the Certification Authority console on DC-01.

## 🙏 Acknowledgment

This lab is part of my Active Directory and Windows Server homelab learning journey. Thanks for taking the time to review my documentation.

## ✍️ Author's Note

This exercise demonstrates how certificate templates, security-group permissions, and user-based Group Policy work together in an Active Directory Certificate Services environment. The certificate was checked from the signed-in user's certificate store on the domain-joined client, then cross-checked in the Certification Authority's issued-certificate records.

## ✅ Closing

The custom user certificate template, template permissions, user auto-enrollment policy, and certificate issuance were configured and verified successfully.

**Lab 79 Completed — Mission Accomplished!**
