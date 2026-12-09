# Lab 80: IIS HTTPS Configuration Using a Self-Signed Certificate and Group Policy

## 🎯 Objective

Create a self-signed certificate in IIS on DC-01, bind it to the Default Web Site using HTTPS on port 443, and distribute the certificate to domain computers through a domain-linked Group Policy Object. Verify that CLIENT-01 can access `https://dc-01.example.com` without a certificate warning after the trusted certificate is deployed.

## 🖥️ Lab Environment

- 🖥️ **Hypervisor:** VMware Workstation
- 🏢 **Operating System:** Windows Server 2022
- 🏢 **Domain Controller / IIS Server:** `DC-01`
- 🌐 **Active Directory Domain:** `example.com`
- 💻 **Domain-Joined Client:** `CLIENT-01`
- 👤 **Configuration Account:** `EXAMPLE\Administrator`
- 🌐 **Website:** Default Web Site
- 🔐 **Certificate Friendly Name:** `Self-signed-Cert`
- 🔗 **HTTPS Port:** `443`
- 🗂️ **Group Policy Object:** `self-cert GPO`
- 📄 **Exported Certificate File:** `self-certificate.cer`
- 🛠️ **Tools:** IIS Manager, MMC, Certificates snap-in, Group Policy Management, Command Prompt, and Internet Explorer

## 📚 Theory — IIS HTTPS and Certificate Trust Through Group Policy

### 1. What Is HTTPS?

HTTPS (Hypertext Transfer Protocol Secure) protects communication between a web browser and a web server using Transport Layer Security (TLS). TLS helps provide encryption, integrity, and server authentication for data exchanged during a web session.

A website must have a suitable server certificate configured for its HTTPS binding. When a client connects, the browser checks the certificate and its trust chain, validity, intended use, and whether the certificate identifies the hostname being visited.

### 2. What Is an SSL/TLS Server Certificate?

A server certificate is a digital certificate that associates a server identity with a public key. It contains information such as the subject, public key, issuer, validity period, and extensions describing permitted uses.

For HTTPS, the certificate is presented by the web server during the TLS handshake. The browser validates the certificate before establishing the secure session. The certificate must be valid for the hostname used in the URL and suitable for server authentication.

### 3. Self-Signed Certificates

A self-signed certificate is signed using its own private key rather than being issued and signed by a separate trusted Certification Authority. It can be useful in isolated labs, development environments, and controlled internal testing.

However, a self-signed certificate is not automatically trusted by other computers. A client that does not trust the certificate will normally display a certificate warning. Administrators can establish trust on managed computers by distributing the appropriate certificate into the Trusted Root Certification Authorities store.

In this lab, IIS on DC-01 creates the `Self-signed-Cert` certificate. The certificate is exported without its private key and distributed to the domain client through Group Policy.

### 4. IIS HTTPS Bindings

An IIS binding connects a website to the network endpoint used to receive requests. A binding can specify the protocol, IP address, port, and host name. For HTTPS, the binding also identifies the SSL/TLS certificate IIS presents to connecting clients.

The Default Web Site in this lab is configured with an HTTPS binding on port `443`, using `Self-signed-Cert`. Port 443 is the standard port for HTTPS.

### 5. Certificate Export and Private-Key Protection

A certificate file with the `.CER` extension can contain the public certificate without its private key. The public certificate is sufficient for clients to establish trust in the certificate's signature; the server must retain its private key to prove its identity during TLS connections.

In this lab, the certificate is exported with **No, do not export the private key** selected and the **DER encoded binary X.509 (.CER)** format. The exported file is named `self-certificate.cer`.

The private key must remain protected on the IIS server. Distributing a public certificate does not require distributing the server's private key.

### 6. Trusted Root Certification Authorities Store

The Trusted Root Certification Authorities certificate store contains certificates that Windows treats as trust anchors. When a self-signed certificate is placed in this store on a client, Windows can trust that certificate as a root for applicable certificate validation.

Trusting a certificate does not make every certificate problem disappear. The certificate must also be valid for the requested hostname, within its validity period, and appropriate for the connection. The successful browser test in this lab confirms that CLIENT-01 accepted the deployed certificate for the tested website.

### 7. Deploying Certificates Through Group Policy

Group Policy allows administrators to centrally configure Windows settings for users and computers in an Active Directory domain. A domain-linked GPO can distribute a trusted root certificate to computers within its scope.

The computer policy location used in this lab is:

```text
Computer Configuration
  → Policies
    → Windows Settings
      → Security Settings
        → Public Key Policies
          → Trusted Root Certification Authorities
```

Importing the certificate into this policy store allows the domain computers that receive the GPO to install it in their local computer Trusted Root Certification Authorities store. This avoids manually importing the certificate on each managed client.

### 8. Group Policy Refresh

Domain computers periodically process Group Policy. Administrators can request an immediate refresh by running:

```cmd
gpupdate /force
```

In this lab, the command is run on both DC-01 and CLIENT-01 after the certificate is imported into the GPO. The client is then used to verify the HTTPS connection and the certificate in its local computer trust store.

## ⚙️ Lab Configuration

### Step 1 — Create a Self-Signed Certificate in IIS on DC-01

1. Sign in to `DC-01` using `EXAMPLE\Administrator`.
2. Open **Server Manager → Tools → Internet Information Services (IIS) Manager**.
3. In the Connections pane, select `DC-01 (EXAMPLE\Administrator)`.
4. In the center pane, double-click **Server Certificates**.
5. In the Actions pane, click **Create Self-Signed Certificate**.
6. Enter the friendly name:

   `Self-signed-Cert`

7. Complete the dialog to create the certificate.

**📸 Screenshot 1 — Self-signed certificate created in IIS Server Certificates**

![Self-signed-Cert created in IIS Server Certificates](screenshots/Screenshot%20(3).png)

### Step 2 — Configure the HTTPS Binding for Default Web Site

1. In IIS Manager, select **Default Web Site** in the Connections pane.
2. In the Actions pane, click **Bindings**.
3. Click **Add**.
4. Set the binding type to **https**.
5. Set the port to `443`.
6. In the **SSL certificate** list, select `Self-signed-Cert`.
7. Click **OK**, then close the Site Bindings window.

**📸 Screenshot 2 — Default Web Site HTTPS binding on port 443 using Self-signed-Cert**

![Default Web Site HTTPS binding configured with Self-signed-Cert](screenshots/Screenshot%20(4).png)

### Step 3 — Confirm the Initial Certificate Warning on CLIENT-01

1. Move to `CLIENT-01` and sign in as Administrator.
2. Open Internet Explorer.
3. Enter the website address:

   `https://dc-01.example.com`

4. Observe the certificate warning indicating that the certificate is not trusted.

This initial result demonstrates that the client does not yet trust the self-signed certificate.

**📸 Screenshot 3 — Initial certificate warning when CLIENT-01 accesses the HTTPS website**

![Initial certificate warning on CLIENT-01](screenshots/Screenshot%20(5).png)

### Step 4 — Export the Certificate from DC-01

1. Return to `DC-01`.
2. Open the MMC console by running:

   ```text
   mmc
   ```

3. Select **File → Add/Remove Snap-in**.
4. Add the **Certificates** snap-in and select the computer account for the local computer.
5. In the Console Root, expand **Trusted Root Certification Authorities** and locate `Self-signed-Cert`, as observed in the lab.
6. Right-click the certificate and select **All Tasks → Export**.
7. In the Certificate Export Wizard, click **Next**.
8. Select **No, do not export the private key**, then click **Next**.
9. Select **DER encoded binary X.509 (.CER)** and click **Next**.
10. Click **Browse** and choose the Desktop as the save location.
11. Enter the file name:

    `self-certificate`

12. Click **Save**, then **Next**.
13. Review the export settings and click **Finish** to complete the wizard.

The exported public certificate is saved on the Desktop as `self-certificate.cer`.

**📸 Screenshot 4 — Certificate Export Wizard configured to export a DER-encoded CER without the private key**

![Certificate exported without the private key in DER encoded X.509 format](screenshots/Screenshot%20(10).png)

### Step 5 — Create and Link the Domain GPO

1. On `DC-01`, open **Server Manager → Tools → Group Policy Management**.
2. Expand the `example.com` domain.
3. Create a new GPO linked to the domain.
4. Name the GPO:

   `self-cert GPO`

5. Right-click `self-cert GPO` and select **Edit**.

### Step 6 — Import the Certificate into the GPO

1. In the Group Policy Management Editor, navigate to:

   ```text
   Computer Configuration
     → Policies
       → Windows Settings
         → Security Settings
           → Public Key Policies
   ```

2. Right-click **Trusted Root Certification Authorities**.
3. Select **All Tasks → Import**.
4. In the Certificate Import Wizard, click **Next**.
5. Click **Browse** and select `self-certificate.cer` from the Desktop.
6. Click **Open**, then **Next**.
7. Leave the certificate store set to **Trusted Root Certification Authorities**.
8. Click **Next**, review the settings, and click **Finish**.
9. Confirm that `Self-signed-Cert` appears under **Trusted Root Certification Authorities** in the policy editor.

**📸 Screenshot 5 — Self-signed-Cert imported into the GPO Trusted Root Certification Authorities policy store**

![Self-signed-Cert imported into Trusted Root Certification Authorities in the GPO](screenshots/Screenshot%20(24).png)

### Step 7 — Update Group Policy on DC-01 and CLIENT-01

1. On `DC-01`, open Command Prompt.
2. Run:

   ```cmd
   gpupdate /force
   ```

3. Wait for the policy update to complete.
4. Move to `CLIENT-01` and open Command Prompt.
5. Run the same command:

   ```cmd
   gpupdate /force
   ```

6. Wait for the client policy update to complete.

### Step 8 — Verify HTTPS Access on CLIENT-01

1. On `CLIENT-01`, open Internet Explorer.
2. Enter:

   `https://dc-01.example.com`

3. Confirm that the Default Web Site opens without the earlier certificate warning.
4. Verify that the browser displays the lock symbol for the HTTPS connection.

**📸 Screenshot 6 — Default Web Site opening on CLIENT-01 over HTTPS without a certificate warning**

![HTTPS website successfully opened on CLIENT-01 with the lock symbol](screenshots/Screenshot%20(27).png)

### Step 9 — Verify the Trusted Certificate on CLIENT-01

1. On `CLIENT-01`, open MMC by running:

   ```text
   mmc
   ```

2. Select **File → Add/Remove Snap-in**.
3. Add the **Certificates** snap-in and select the computer account for the local computer.
4. Click **OK**.
5. In Console Root, expand **Trusted Root Certification Authorities**.
6. Select **Certificates**.
7. Locate `Self-signed-Cert` and confirm that it is present in the client computer's trusted root store.

**📸 Screenshot 7 — Self-signed-Cert visible in CLIENT-01 Trusted Root Certification Authorities**

![Self-signed-Cert verified in the CLIENT-01 Trusted Root Certification Authorities store](screenshots/Screenshot%20(28).png)

## 🔎 Verification

- Confirm that IIS Server Certificates on DC-01 contains `Self-signed-Cert`.
- Confirm that Default Web Site has an HTTPS binding on port `443`.
- Confirm that the HTTPS binding uses `Self-signed-Cert`.
- Confirm that CLIENT-01 initially displayed a certificate warning before the certificate was deployed.
- Confirm that the certificate was exported without its private key.
- Confirm that the export format was DER encoded binary X.509 (`.CER`).
- Confirm that the exported file was named `self-certificate.cer` and saved on the Desktop.
- Confirm that the domain-linked GPO is named `self-cert GPO`.
- Confirm that the certificate was imported under **Computer Configuration → Policies → Windows Settings → Security Settings → Public Key Policies → Trusted Root Certification Authorities**.
- Confirm that `gpupdate /force` was run on DC-01 and CLIENT-01.
- Confirm that `https://dc-01.example.com` opens on CLIENT-01 without a certificate warning.
- Confirm that the browser displays the HTTPS lock symbol.
- Confirm that `Self-signed-Cert` is present in CLIENT-01's local computer Trusted Root Certification Authorities store.

## ⚠️ Important Notes

- This lab uses an IIS-generated **self-signed certificate**. It does not enroll a Web Server certificate from the Enterprise CA configured in the previous AD CS labs.
- The certificate is exported without its private key. The private key remains on the IIS server and must not be distributed through Group Policy.
- The GPO is linked at the `example.com` domain level and the certificate is deployed through **Computer Configuration**.
- The certificate is imported into the **Trusted Root Certification Authorities** policy store so that domain computers receiving the GPO can trust it.
- Trusting a certificate does not correct a hostname mismatch, an expired certificate, or an unsuitable certificate purpose. The certificate must also be valid for the hostname used by the client.
- A self-signed certificate is suitable for controlled testing, but a production-facing website should use a certificate issued by a trusted public or organizational CA and follow the organization's certificate lifecycle and security policies.
- The certificate warning was observed before deployment; the successful HTTPS connection and lock symbol were verified after Group Policy was refreshed on CLIENT-01.

## 🎯 Expected Result

The Default Web Site on DC-01 is configured with an HTTPS binding on port `443` and uses the `Self-signed-Cert` certificate. The public certificate is exported in DER-encoded CER format without its private key and imported into the domain-linked `self-cert GPO` under Trusted Root Certification Authorities.

After Group Policy is refreshed on DC-01 and CLIENT-01, the client trusts the deployed certificate. The address `https://dc-01.example.com` opens in Internet Explorer without a certificate warning, the browser displays the lock symbol, and the certificate is visible in CLIENT-01's local computer Trusted Root Certification Authorities store.

## 🌍 Real-World Use Case

Organizations may use Group Policy to distribute trusted root certificates to domain-joined computers when internal applications and services rely on certificates issued by an internal PKI. Centralized deployment reduces the need to configure every workstation manually and helps keep certificate trust settings consistent across managed computers.

For production HTTPS services, organizations should generally use certificates issued by a properly managed internal or public CA rather than relying on self-signed certificates. The same Group Policy approach can be used to distribute the root CA certificate when domain computers need to trust an organization's internal certificate hierarchy.

## 📌 Outcome

Created the `Self-signed-Cert` certificate in IIS on DC-01 and configured the Default Web Site to use HTTPS on port `443`. Exported the certificate without its private key in DER-encoded X.509 CER format, created the domain-linked `self-cert GPO`, and imported the certificate into the Trusted Root Certification Authorities policy store. After running `gpupdate /force` on DC-01 and CLIENT-01, successfully accessed `https://dc-01.example.com` from CLIENT-01 without a certificate warning and verified the certificate in the client's Trusted Root Certification Authorities store.

## 🙏 Acknowledgment

This lab is part of my Active Directory homelab learning journey. Thanks for taking the time to review my documentation.

## ✍️ Author's Note

This exercise demonstrates how an IIS HTTPS binding, a self-signed certificate, and computer-based Group Policy work together. The initial browser warning showed that the client did not yet trust the certificate. Exporting only the public certificate and deploying it through the domain GPO allowed CLIENT-01 to trust the certificate and access the test website over HTTPS.

## ✅ Closing

The IIS HTTPS binding was configured successfully on DC-01, and the self-signed certificate was distributed to domain computers through Group Policy. CLIENT-01 accessed the website securely without a certificate warning, and the trusted certificate was verified in the client computer's certificate store.
