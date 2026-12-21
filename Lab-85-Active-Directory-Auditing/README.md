# Lab 85: Active Directory Auditing

## 🎯 Objective

Configure Advanced Audit Policy settings on DC-01, perform practical authentication and Active Directory management activities from DC-01 and CLIENT-01, and inspect the corresponding events in the Windows Security log. This lab covers Kerberos account logon activity, account lockout, user-account management, file-share access, and security-group membership changes.

## 🖥️ Lab Environment

- 🖥️ **Hypervisor:** VMware Workstation
- 🏢 **Operating System:** Windows Server 2022
- 🌐 **Active Directory Domain:** `example.com`
- 🖥️ **Domain Controller:** `DC-01`
- 🖥️ **Domain-joined Client:** `CLIENT-01`
- 🏢 **Organizational Unit:** `IT`
- 👤 **Domain User:** `user1` (Account Logon demonstration)
- 👤 **Domain User:** `user2` (Account Lockout demonstration)
- 👤 **Test User:** `new-user` (User Account Management demonstration)
- 👥 **Security Group:** `IT_Users-Group`
- 👤 **Group Member:** `IT_user1` (logon name: `user1`)
- 🗂️ **File Share:** `AUDIT_SHARE`
- 🛠️ **Tools:** Group Policy Management, Active Directory Users and Computers (ADUC), Event Viewer, and Command Prompt

## 📚 Theory — Active Directory Auditing

### 1. What Is Active Directory Auditing?

Active Directory auditing records selected security-related activities in the Windows Security event log. Administrators can use these records to investigate authentication attempts, account lockouts, user-account changes, security-group membership changes, and access to shared resources.

Auditing provides visibility into activity in a domain environment. Event details can help establish what happened, which account performed an action, which account or resource was affected, and when the event was recorded.

### 2. Advanced Audit Policy Configuration

Windows Server provides Advanced Audit Policy Configuration to control which categories and subcategories of security activity are audited. These settings can be deployed through Group Policy so that domain controllers record selected security events.

The policy settings used in this lab are located under:

`Computer Configuration → Policies → Windows Settings → Security Settings → Advanced Audit Policy Configuration → Audit Policies`

**Success** auditing records successful activity, while **Failure** auditing records unsuccessful attempts. Enabling both allows the administrator to review successful operations as well as failed attempts for the selected subcategory.

### 3. Account Logon and Kerberos Auditing

Account Logon auditing records authentication activity handled by a domain controller, including Kerberos authentication and service-ticket requests. In this lab, Success and Failure auditing are enabled for the following subcategories:

- Audit Credential Validation
- Audit Kerberos Authentication Service
- Audit Kerberos Service Ticket Operations
- Audit Other Account Logon Events

Kerberos uses tickets to authenticate users and access network services. A Ticket-Granting Ticket (TGT) is obtained during the initial authentication process. The client can then request service tickets to access services in the domain.

Relevant event IDs observed in this lab include:

| Event ID | Description |
|---|---|
| `4771` | Kerberos pre-authentication failed |
| `4768` | A Kerberos authentication ticket (TGT) was requested |
| `4769` | A Kerberos service ticket was requested |

A failed Kerberos pre-authentication event can help identify an unsuccessful authentication attempt. Events 4768 and 4769 provide records of TGT and service-ticket requests.

### 4. Account Lockout Auditing

An account lockout policy defines how many invalid sign-in attempts are permitted before a domain account is locked. This helps protect accounts against repeated password-guessing attempts.

In this lab, the **Account Lockout Threshold** is configured to **3 invalid logon attempts** through the Default Domain Policy. Event ID **4740** records when a domain user account is locked out.

After the account is unlocked in Active Directory Users and Computers, Event ID **4767** records that a user account was unlocked.

### 5. User Account Management Auditing

User Account Management auditing records changes to domain user accounts. Examples include creating, enabling, disabling, and deleting user accounts.

The following event IDs were verified during this lab:

| Event ID | Description |
|---|---|
| `4720` | A user account was created |
| `4722` | A user account was enabled |
| `4725` | A user account was disabled |
| `4726` | A user account was deleted |

These events help administrators identify account lifecycle changes and review which account performed the operation.

### 6. File Share Auditing

File Share auditing records activity involving shared folders accessed over the network. It helps administrators review network-share access and investigate detailed access checks against shared resources.

| Event ID | Description |
|---|---|
| `5140` | A network share object was accessed |
| `5145` | A network share object was checked to see whether the client can be granted desired access |

Event 5140 records access to a network share. Event 5145 provides more detailed information about an access check, including the share and requested access.

### 7. Security Group Management Auditing

Security Group Management auditing records changes to security-group membership and other group-management activity.

For a **security-enabled global group**, the following event IDs are relevant:

| Event ID | Description |
|---|---|
| `4728` | A member was added to a security-enabled global group |
| `4729` | A member was removed from a security-enabled global group |

The event details can identify the member, target group, and account that performed the change. Different event IDs are used for other group scopes.

### 8. Reviewing Security Events

Security events can be reviewed in **Event Viewer → Windows Logs → Security**. The **Filter Current Log** option allows an administrator to filter the log by Event ID.

When investigating an event, review its General and Details information. Useful fields may include the subject account, target account or group, member name, caller computer, share name, and access information.

## ⚙️ Lab Configuration

### Step 1 — Create the AD-Auditing-GPO and Configure Account Logon Auditing

1. On `DC-01`, open **Server Manager → Tools → Group Policy Management**.
2. Expand the domain and select **Domain Controllers**.
3. Create a new Group Policy Object named:

   `AD-Auditing-GPO`

4. Right-click the new GPO and select **Edit**.
5. In Group Policy Management Editor, navigate to:

   `Computer Configuration → Policies → Windows Settings → Security Settings → Advanced Audit Policy Configuration → Audit Policies → Account Logon`

6. Open **Audit Credential Validation**.
7. On the **Policy** tab, select **Configure the following audit events**.
8. Check both **Success** and **Failure**, then click **Apply → OK**.
9. Repeat the same configuration for:
   - **Audit Kerberos Authentication Service**
   - **Audit Kerberos Service Ticket Operations**
   - **Audit Other Account Logon Events**
10. Close the policy editor.
11. Open Command Prompt and run:

    ```cmd
    gpupdate
    ```

**📸 Screenshot 1 — AD-Auditing-GPO under the Domain Controllers OU**

![AD-Auditing-GPO](screenshots/Screenshot%20(1).png)

**📸 Screenshot 2 — Account Logon audit subcategories configured for Success and Failure**

![Account Logon audit policy](screenshots/Screenshot%20(8).png)

### Step 2 — Demonstrate Kerberos Account Logon Auditing

1. On `CLIENT-01`, attempt to sign in as the existing domain user `user1` using an intentionally incorrect password.
2. On `DC-01`, open **Server Manager → Tools → Event Viewer**.
3. Navigate to **Windows Logs → Security** and refresh the log.
4. Locate Event ID `4771` and review the Kerberos pre-authentication failure.
5. Return to `CLIENT-01` and sign in as `user1` using the correct password.
6. Return to the Security log on `DC-01` and refresh it.
7. Verify Event ID `4768`, which records a Kerberos authentication ticket (TGT) request.
8. Verify Event ID `4769`, which records a Kerberos service-ticket request.

**📸 Screenshot 3 — Event ID 4771 showing failed Kerberos pre-authentication**

![Kerberos pre-authentication failure](screenshots/Screenshot%20(10).png)

**📸 Screenshot 4 — Event IDs 4768 and 4769 after successful user1 logon**

![Kerberos ticket request events](screenshots/Screenshot%20(11).png)
![Kerberos ticket request events](screenshots/Screenshot%20(12).png)

### Step 3 — Configure Account Lockout and User Account Management Auditing

1. In Group Policy Management on `DC-01`, right-click **Default Domain Policy** under `example.com` and select **Edit**.
2. Navigate to:

   `Computer Configuration → Policies → Windows Settings → Security Settings → Account Policies → Account Lockout Policy`

3. Open **Account Lockout Threshold** and set it to:

   **3 invalid logon attempts**

4. Click **Apply → OK**.
5. In the same policy editor, navigate to:

   `Computer Configuration → Policies → Windows Settings → Security Settings → Advanced Audit Policy Configuration → Audit Policies → Account Management`

6. Open **Audit User Account Management**.
7. On the **Policy** tab, select **Configure the following audit events** and enable both **Success** and **Failure**.
8. Click **Apply → OK**.
9. Open Command Prompt and run:

   ```cmd
   gpupdate
   ```

**📸 Screenshot 5 — Account Lockout Threshold configured to three invalid logon attempts**

![Account lockout threshold](screenshots/Screenshot%20(14).png)

**📸 Screenshot 6 — Audit User Account Management configured for Success and Failure**

![User Account Management audit policy](screenshots/Screenshot%20(15).png)

### Step 4 — Demonstrate Account Lockout and Unlocking

1. On `CLIENT-01`, attempt to sign in as the existing domain user `user2` with an incorrect password more than three times.
2. Confirm that the `user2` account becomes locked out.
3. On `DC-01`, open **Event Viewer → Windows Logs → Security**.
4. Select **Filter Current Log** from the right-hand Actions pane.
5. Enter Event ID:

   `4740`

6. Apply the filter and verify the account-lockout event for `user2`.
7. Open **Active Directory Users and Computers** on `DC-01`.
8. Locate `user2`, right-click the account, and select **Properties**.
9. Open the **Account** tab, select **Unlock account**, then click **Apply → OK**.
10. Return to Event Viewer and refresh the Security log.
11. Verify Event ID `4767`, which records that the user account was unlocked.

**📸 Screenshot 7 — Event ID 4740 showing the user2 account lockout**

![User2 account lockout event](screenshots/Screenshot%20(18).png)

**📸 Screenshot 8 — Event ID 4767 showing the user2 account was unlocked**

![User2 account unlocked event](screenshots/Screenshot%20(20).png)

### Step 5 — Demonstrate User Account Management Events

1. On `DC-01`, open **Active Directory Users and Computers**.
2. Navigate to the **Users** container.
3. Create a new user account named:

   `new-user`

4. Open **Event Viewer → Windows Logs → Security** and refresh the log.
5. Verify Event ID `4720`, which records that the user account was created.
6. Return to ADUC, right-click `new-user`, and select **Disable Account**.
7. Refresh the Security log and verify Event ID `4725`.
8. Return to ADUC and enable `new-user` again.
9. Refresh the Security log and verify Event ID `4722`.
10. Return to ADUC and delete `new-user`.
11. Refresh the Security log and verify Event ID `4726`.

**📸 Screenshot 9 — Event ID 4720 showing new-user account creation**

![User account created event](screenshots/Screenshot%20(22).png)

**📸 Screenshot 10 — Event IDs 4725, 4722, and 4726 for new-user account changes**

![User account management events](screenshots/Screenshot%20(23).png)
![User account management events](screenshots/Screenshot%20(24).png)
![User account management events](screenshots/Screenshot%20(25).png)

### Step 6 — Configure File Share Auditing

1. On `DC-01`, open **Group Policy Management** and edit **Default Domain Policy**.
2. Navigate to:

   `Computer Configuration → Policies → Windows Settings → Security Settings → Advanced Audit Policy Configuration → Audit Policies → Object Access`

3. Open **Audit File Share**.
4. On the **Policy** tab, select **Configure the following audit events** and enable both **Success** and **Failure**.
5. Click **Apply → OK**.
6. Repeat the same configuration for **Audit Detailed File Share**.
7. Open Command Prompt and run:

   ```cmd
   gpupdate
   ```

**📸 Screenshot 11 — Audit File Share and Audit Detailed File Share configured for Success and Failure**

![File Share audit policy](screenshots/Screenshot%20(27).png)

### Step 7 — Create and Access the AUDIT_SHARE Folder

1. On `DC-01`, create a folder named:

   `AUDIT_SHARE`

2. Share the folder with **Everyone** and grant **Full Control** at the share-permission level.
3. On `CLIENT-01`, enter the following UNC path in File Explorer's address bar:

   `\\\\dc-01\\AUDIT_SHARE`

4. Inside the shared folder, create a text file named:

   `Audit-Test.txt`

5. Open the file and enter:

   `This is a share audit test`

6. On `DC-01`, open **Event Viewer → Windows Logs → Security**.
7. Use **Filter Current Log** to filter for Event ID `5140` and verify the network-share access event.
8. Filter for Event ID `5145` and verify the detailed network-share access check.

**📸 Screenshot 12 — AUDIT_SHARE folder and its share permissions on DC-01**

![AUDIT_SHARE folder and sharing](screenshots/Screenshot%20(29).png)

**📸 Screenshot 13 — Audit-Test.txt created from CLIENT-01 in AUDIT_SHARE**

![Audit test file in network share](screenshots/Screenshot%20(31).png)

**📸 Screenshot 14 — Event IDs 5140 and 5145 for AUDIT_SHARE**

![File share audit events](screenshots/Screenshot%20(32).png)
![File share audit events](screenshots/Screenshot%20(33).png)

### Step 8 — Configure Security Group Management Auditing

1. On `DC-01`, open **Group Policy Management** and edit **Default Domain Policy**.
2. Navigate to:

   `Computer Configuration → Policies → Windows Settings → Security Settings → Advanced Audit Policy Configuration → Audit Policies → Account Management`

3. Open **Audit Security Group Management**.
4. On the **Policy** tab, select **Configure the following audit events**.
5. Enable both **Success** and **Failure**.
6. Click **Apply → OK**.
7. Open Command Prompt and run:

   ```cmd
   gpupdate
   ```

**📸 Screenshot 15 — Audit Security Group Management configured for Success and Failure**

![Security Group Management audit policy](screenshots/Screenshot%20(34).png)

### Step 9 — Demonstrate Security Group Membership Auditing

1. On `DC-01`, open **Active Directory Users and Computers**.
2. Navigate to the **IT** OU.
3. Right-click `IT_Users-Group` and open **Properties**.
4. Select the **Members** tab.
5. Select `IT_user1` (logon name: `user1`) and click **Remove**.
6. On `DC-01`, open **Event Viewer → Windows Logs → Security**.
7. Filter the log for Event ID `4729`.
8. Verify that the event records the removal of `IT_user1` from `IT_Users-Group`.
9. Return to the **Members** tab of `IT_Users-Group` and add `IT_user1` back to the group.
10. Refresh or filter the Security log for Event ID `4728`.
11. Verify that the event records the addition of `IT_user1` to `IT_Users-Group`.

**📸 Screenshot 16 — Event ID 4729 showing IT_user1 removed from IT_Users-Group**

![Security group member removal event](screenshots/Screenshot%20(37).png)

**📸 Screenshot 17 — Event ID 4728 showing IT_user1 added back to IT_Users-Group**

![Security group member addition event](screenshots/Screenshot%20(38).png)

## 🔎 Verification

The following events were observed in the Windows Security log during the practical demonstrations:

| Event ID | Auditing area | Verified activity |
|---|---|---|
| `4771` | Account Logon | Failed Kerberos pre-authentication after an incorrect password was entered for `user1` |
| `4768` | Account Logon | Kerberos TGT request after successful `user1` logon |
| `4769` | Account Logon | Kerberos service-ticket request |
| `4740` | Account Lockout | `user2` locked out after repeated incorrect password attempts |
| `4767` | Account Lockout / Account Management | `user2` account unlocked through ADUC |
| `4720` | User Account Management | `new-user` created |
| `4725` | User Account Management | `new-user` disabled |
| `4722` | User Account Management | `new-user` enabled |
| `4726` | User Account Management | `new-user` deleted |
| `5140` | File Share | Network access to `AUDIT_SHARE` |
| `5145` | File Share | Detailed access check for `AUDIT_SHARE` |
| `4729` | Security Group Management | `IT_user1` removed from `IT_Users-Group` |
| `4728` | Security Group Management | `IT_user1` added back to `IT_Users-Group` |

## ⚠️ Important Notes

- The `AD-Auditing-GPO` was created under the **Domain Controllers** OU for the Account Logon audit configuration.
- The account lockout threshold and the User Account Management, File Share, and Security Group Management audit settings were configured through the **Default Domain Policy**, as performed in this lab.
- Both Success and Failure auditing were enabled for the four Account Logon subcategories, Audit User Account Management, Audit File Share, Audit Detailed File Share, and Audit Security Group Management.
- The account lockout threshold was set to three invalid logon attempts. The test was performed using the existing `user2` account.
- The user-account lifecycle test used `new-user` in the **Users** container. The account was created, disabled, enabled, and deleted.
- The file-share test used the `AUDIT_SHARE` folder and the file `Audit-Test.txt`, created from CLIENT-01.
- `IT_user1` was added back to `IT_Users-Group` after the membership-removal event was verified.
- Event IDs 4728 and 4729 apply to security-enabled global groups. Other group scopes use different event IDs.
- Event ID 4776 relates to NTLM credential validation; the Kerberos events observed in this lab were 4771, 4768, and 4769.
- The Everyone Full Control share permission was used for this isolated lab demonstration. Production shares should use permissions appropriate to the organization's access-control requirements.
- Security log contents depend on the audit policy in effect and the actions performed. An event should be recorded as verified only when it is present in the Security log.

## 🎯 Expected Result

The selected Advanced Audit Policy settings are configured on DC-01 through the GPOs used in the lab. The Windows Security log records the demonstrated Kerberos authentication activity, account lockout and unlocking, user-account lifecycle changes, network-share access, and security-group membership changes. The relevant event IDs are reviewed in Event Viewer to connect each administrative or authentication action with its audit record.

## 🌍 Real-World Use Case

Organizations need visibility into authentication activity and changes made to domain accounts, group memberships, and shared resources. Auditing can help administrators investigate failed sign-in attempts, identify the source of an account lockout, determine when a user account was created or disabled, and review access to network shares.

For example, when an employee reports unexpected access to a shared folder, an administrator can review file-share events and security-group membership changes to help understand which account accessed the share and whether a group change may be relevant.

## 📌 Outcome

Created the `AD-Auditing-GPO` under the Domain Controllers OU and configured Account Logon auditing for Success and Failure across the four selected subcategories. Configured the account lockout threshold and additional auditing through Default Domain Policy. Demonstrated Kerberos authentication, account lockout and unlocking, user-account creation and lifecycle changes, file-share access, and security-group membership changes. Verified the corresponding Security event IDs, including 4771, 4768, 4769, 4740, 4767, 4720, 4725, 4722, 4726, 5140, 5145, 4729, and 4728.

## 🙏 Acknowledgment

This lab is part of my Active Directory homelab learning journey. Thanks for taking the time to review my documentation.

## ✍️ Author's Note

This lab provided practical experience with configuring Advanced Audit Policy settings and investigating the events generated by common domain activities. Testing both unsuccessful and successful authentication, changing account states, accessing a network share, and modifying group membership helped connect administrative actions with their corresponding Windows Security events.

## ✅ Closing

The Active Directory auditing demonstrations in Lab 85 are complete. The configured policies recorded the selected authentication, account-management, file-share, and security-group activities, and the corresponding events were reviewed on DC-01.
