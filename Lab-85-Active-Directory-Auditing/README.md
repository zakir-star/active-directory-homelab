# Lab 85: Active Directory Auditing

## 🎯 Objective

Configure selected Advanced Audit Policy settings on DC-01, perform practical Active Directory and file-share activities, and review the resulting security events in Event Viewer. This lab demonstrates how auditing helps administrators track authentication activity, account lockouts, user-account changes, security-group membership changes, and access to shared resources.

## 🖥️ Lab Environment

- 🖥️ **Hypervisor:** VMware Workstation
- 🏢 **Operating System:** Windows Server 2022
- 🌐 **Active Directory Domain:** `example.com`
- 🖥️ **Domain Controller:** `DC-01`
- 🖥️ **Domain-joined Client:** `CLIENT-01`
- 🏢 **Organizational Unit:** `IT`
- 👤 **Existing Domain User:** `user2` (account-lockout demonstration)
- 👤 **Existing Domain User:** `new-user` (user-account management demonstration)
- 👥 **Security Group:** `IT_Users-Group`
- 🗂️ **File Share:** `AUDIT_SHARE`
- 🛠️ **Tools:** Group Policy Management, Active Directory Users and Computers (ADUC), Event Viewer, and Command Prompt

## 📚 Theory — Active Directory Auditing

### 1. What Is Active Directory Auditing?

Active Directory auditing records selected security-related activities in the Windows Security event log. Administrators can use these records to investigate authentication attempts, account changes, group membership changes, and access to shared resources.

Auditing provides visibility into activity in a domain environment. It helps administrators establish what happened, which account performed an action, which account or resource was affected, and when the event was recorded.

### 2. Advanced Audit Policy Configuration

Windows Server provides Advanced Audit Policy Configuration to control which categories and subcategories of security activity are audited. Policies can be configured through Group Policy and applied to domain controllers.

The policy settings used in this lab are located under:

`Computer Configuration → Policies → Windows Settings → Security Settings → Advanced Audit Policy Configuration → System Audit Policies`

Success auditing records successful activity. Failure auditing records unsuccessful attempts. The appropriate setting depends on the activity being monitored.

### 3. Account Logon Auditing

Account Logon auditing records credential-validation activity handled by a computer, such as a domain controller. The **Audit Credential Validation** subcategory can record successful and failed validation attempts.

Event ID **4776** is associated with credential validation using NTLM. Its details can help identify the account whose credentials were validated and the source workstation involved.

### 4. Account Lockout Auditing

Account Lockout auditing records when an account is locked out after repeated unsuccessful sign-in attempts. A domain account lockout policy defines the number of invalid attempts allowed before an account is locked.

Event ID **4740** records an account lockout. The event includes the locked account name and the caller computer name, which can help an administrator identify where the lockout originated.

### 5. User Account Management Auditing

User Account Management auditing records changes to domain user accounts. Examples include creating, enabling, disabling, and deleting user accounts.

Relevant Security event IDs include:

| Event ID | Description |
|---|---|
| `4720` | A user account was created |
| `4722` | A user account was enabled |
| `4725` | A user account was disabled |
| `4726` | A user account was deleted |

The event details identify the account that performed the operation and the affected user account.

### 6. Security Group Management Auditing

Security Group Management auditing records changes to security-group membership and other security-group management activity.

For a **global security group**, the following events are relevant:

| Event ID | Description |
|---|---|
| `4728` | A member was added to a security-enabled global group |
| `4729` | A member was removed from a security-enabled global group |

The event details identify the member, target group, and account that performed the change. Event IDs differ for domain-local and universal security groups.

### 7. File Share Auditing

File Share auditing records access to shared folders over the network. It helps administrators review which network shares were accessed and investigate detailed share-access activity.

| Event ID | Description |
|---|---|
| `5140` | A network share object was accessed |
| `5145` | A network share object was checked to see whether the client can be granted desired access |

Event 5140 records network-share access. Event 5145 provides more detailed information about the access check, including the share and requested access.

### 8. Reviewing Security Events

Security events can be reviewed in **Event Viewer → Windows Logs → Security**. The **Filter Current Log** option allows an administrator to filter the log by one or more Event IDs.

When investigating an event, review its General and Details information. Useful fields may include the subject account, target account or group, member name, caller computer, share name, and access information.

## ⚙️ Lab Configuration

### Step 1 — Configure Account Logon Auditing

1. On `DC-01`, open **Server Manager → Tools → Group Policy Management**.
2. Edit the **Default Domain Policy**.
3. Navigate to:

   `Computer Configuration → Policies → Windows Settings → Security Settings → Advanced Audit Policy Configuration → System Audit Policies → Account Logon`

4. Under **Account Logon**, review and configure the relevant subcategories used in this demonstration, including **Audit Credential Validation**, **Audit Kerberos Authentication Service**, **Audit Kerberos Service Ticket Operations**, and **Audit Other Account Logon Events**.
5. For **Audit Credential Validation**, select **Configure the following audit events** and enable **Success** and **Failure**.
6. Apply the selected settings and close the policy editor.

**📸 Screenshot 1 — Audit Credential Validation policy configured on DC-01**

![Audit Credential Validation policy](screenshots/Screenshot%20(1).png)

### Step 2 — Configure and Demonstrate Account Lockout Auditing

1. In Group Policy Management on `DC-01`, edit the **Default Domain Policy**.
2. Navigate to **Advanced Audit Policy Configuration → System Audit Policies → Logon/Logoff**.
3. Open **Audit Account Lockout** and enable **Success**.
4. Apply the policy and refresh Group Policy.
5. Use the existing domain account `user2`; do not create another account.
6. From `CLIENT-01`, make the unsuccessful sign-in attempts used in the demonstration until `user2` is locked out.
7. On `DC-01`, open **Event Viewer → Windows Logs → Security**.
8. Select **Filter Current Log**, enter Event ID `4740`, and apply the filter.
9. Review the event and confirm the target account is `user2` and the caller computer is `CLIENT-01`.

**📸 Screenshot 2 — Event ID 4740 showing the user2 account lockout**

![Account lockout event](screenshots/Screenshot%20(2).png)

### Step 3 — Demonstrate User Account Management Auditing

1. On `DC-01`, open **Group Policy Management** and edit the **Default Domain Policy**.
2. Navigate to **Advanced Audit Policy Configuration → System Audit Policies → Account Management**.
3. Open **Audit User Account Management** and enable the required Success auditing.
4. Apply the policy and refresh Group Policy.
5. Open **Active Directory Users and Computers**.
6. Navigate to the **IT** OU and locate the existing account `new-user`.
7. Right-click `new-user` and select **Disable Account**.
8. Confirm the account is disabled.
9. Open **Event Viewer → Windows Logs → Security**.
10. Use **Filter Current Log** to review Event ID `4725`.
11. Confirm that the event identifies `new-user` as the disabled account.
12. Review the Security log for Event ID `4726`, which records a user-account deletion, as observed during this lab.

**📸 Screenshot 3 — Event ID 4725 for the disabled new-user account**

![User account disabled event](screenshots/Screenshot%20(3).png)

**📸 Screenshot 4 — Event ID 4726 observed in the Security log**

![User account deletion event](screenshots/Screenshot%20(4).png)

### Step 4 — Demonstrate File Share Auditing

1. On `DC-01`, configure the required File Share auditing under **Advanced Audit Policy Configuration → System Audit Policies → Object Access**.
2. Use the existing shared folder named `AUDIT_SHARE`.
3. From `CLIENT-01`, access the `AUDIT_SHARE` network share.
4. On `DC-01`, open **Event Viewer → Windows Logs → Security**.
5. Filter the Security log for Event ID `5140` and verify the network-share access event.
6. Filter the Security log for Event ID `5145` and verify the detailed share-access check.
7. Review the event details to identify the share and the client account or workstation involved.

**📸 Screenshot 5 — Event ID 5140 for AUDIT_SHARE access**

![Network share access event](screenshots/Screenshot%20(5).png)

**📸 Screenshot 6 — Event ID 5145 for AUDIT_SHARE access check**

![Detailed file share audit event](screenshots/Screenshot%20(6).png)

### Step 5 — Configure and Demonstrate Security Group Management Auditing

1. On `DC-01`, open **Server Manager → Tools → Group Policy Management**.
2. Edit the **Default Domain Policy**.
3. Navigate to:

   `Computer Configuration → Policies → Windows Settings → Security Settings → Advanced Audit Policy Configuration → System Audit Policies → Account Management`

4. Open **Audit Security Group Management**.
5. Select **Configure the following audit events**.
6. Enable **Success** and leave **Failure** unchecked.
7. Click **Apply → OK**.
8. Open Command Prompt as Administrator and run:

   ```cmd
   gpupdate /force
   ```

9. Open **Active Directory Users and Computers** and navigate to the **IT** OU.
10. Open the properties of the existing user `IT_user1` and select the **Member Of** tab.
11. Select `IT_Users-Group` and remove the user from the group.
12. On `DC-01`, open **Event Viewer → Windows Logs → Security** and filter for Event ID `4729`.
13. Verify that the event records the removal of `IT_user1` from `IT_Users-Group`.
14. Return to the `IT_user1` account's **Member Of** tab and add `IT_Users-Group) back.
15. Filter the Security log for Event ID `4728`.
16. Verify that the event records the addition of `IT_user1` to `IT_Users-Group`.

**📸 Screenshot 7 — Event ID 4729 showing IT_user1 removed from IT_Users-Group**

![Security group member removal event](screenshots/Screenshot%20(7).png)

**📸 Screenshot 8 — Event ID 4728 showing IT_user1 added back to IT_Users-Group**

![Security group member addition event](screenshots/Screenshot%20(8).png)

## 🔎 Verification

The following Security events were verified during the practical demonstrations:

| Event ID | Auditing area | Verified activity |
|---|---|---|
| `4740` | Account Lockout | Existing account `user2` locked after three unsuccessful sign-in attempts; caller computer `CLIENT-01` |
| `4725` | User Account Management | Existing account `new-user` disabled |
| `4726` | User Account Management | User-account deletion event observed in the Security log |
| `5140` | File Share | Access to `AUDIT_SHARE` from `CLIENT-01` |
| `5145` | File Share | Detailed access check for `AUDIT_SHARE` |
| `4729` | Security Group Management | `IT_user1` removed from `IT_Users-Group` |
| `4728` | Security Group Management | `IT_user1` added back to `IT_Users-Group` |

The **Audit Credential Validation** subcategory was configured for Success and Failure. Event ID `4776` is the relevant NTLM credential-validation event for this policy.

## ⚠️ Important Notes

- The demonstrations used existing domain accounts and the existing `IT_Users-Group`; no additional security group was required for the final membership-change demonstration.
- The account-lockout test used the existing `user2` account and a threshold of three invalid attempts.
- The account `IT_user1` was restored to `IT_Users-Group` after the removal event was verified.
- Event IDs `4728` and `4729` apply to security-enabled global groups. Other group scopes use different event IDs.
- Security log contents depend on the audit policy in effect and the actions performed. An event should be documented as verified only when it is present in the Security log.
- The lab is performed in an isolated learning environment. Account lockout and account-management tests should be carried out only with authorized test accounts.

## 🎯 Expected Result

Selected Advanced Audit Policy settings are configured on DC-01, and the Security log provides records for the demonstrated authentication, account-management, file-share, and security-group activities. The practical checks show how Event Viewer can be used to identify account lockouts, user-account changes, network-share access, and security-group membership changes.

## 🌍 Real-World Use Case

In an organization, administrators and security teams need visibility into changes made to domain accounts, group memberships, and shared resources. Auditing can help investigate repeated failed sign-in attempts, identify the source of an account lockout, determine who changed a user's account state, and review access to sensitive network shares.

For example, when an employee reports that access to a shared folder has stopped working, the Security log can help an administrator review share-access events and determine whether a group-membership change or access check is relevant to the investigation.

## 📌 Outcome

Configured selected Advanced Audit Policy settings and completed practical demonstrations covering account logon, account lockout, user account management, file-share auditing, and security-group management. Verified the relevant Security events, including account lockout (4740), user-account changes (4725 and 4726), file-share activity (5140 and 5145), and security-group membership changes (4729 and 4728). The existing `IT_user1` account was added back to `IT_Users-Group` after the removal test.

## 🙏 Acknowledgment

This lab is part of my Active Directory homelab learning journey. Thanks for taking the time to review my documentation.

## ✍️ Author's Note

This lab provided practical experience with configuring audit policies and investigating security events generated by common domain activities. Reviewing the event details helped connect the administrative action with the corresponding record in the Windows Security log.

## ✅ Closing

The Active Directory auditing demonstrations in Lab 85 are complete. Selected account, file-share, and security-group activities were performed and their corresponding Security events were reviewed on DC-01.
