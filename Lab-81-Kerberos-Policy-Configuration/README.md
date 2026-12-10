# Lab 81: Kerberos Policy Configuration and Verification

## 🎯 Objective

Review the default Kerberos policy settings in the Default Domain Policy, configure the maximum lifetime for service tickets and user tickets to **8 hours**, retain the remaining Kerberos policy defaults, refresh Group Policy, and inspect Kerberos ticket information with the `klist` command before and after the change.

## 🖥️ Lab Environment

- 🖥️ **Hypervisor:** VMware Workstation
- 🏢 **Operating System:** Windows Server 2022
- 🏢 **Domain Controller:** `DC-01`
- 🌐 **Active Directory Domain:** `example.com`
- 📋 **Group Policy Object:** Default Domain Policy
- 🔐 **Policy Area:** Kerberos Policy
- 🛠️ **Tools:** Server Manager, Group Policy Management, Group Policy Management Editor, and Command Prompt
- 💻 **Verification Command:** `klist`
- 🔄 **Policy Refresh Command:** `gpupdate /force`

## 📚 Theory — Kerberos Authentication and Kerberos Policy

### 1. What Is Kerberos?

Kerberos is a network authentication protocol that uses tickets to authenticate users and services. In an Active Directory domain, Kerberos is the primary authentication protocol for many domain sign-in and resource-access scenarios.

Instead of repeatedly sending a user's password across the network, Kerberos uses encrypted tickets issued by the Key Distribution Center (KDC). In a Windows domain, the KDC service runs on domain controllers and uses information stored in Active Directory to help authenticate domain identities.

### 2. Key Kerberos Components

- **Key Distribution Center (KDC):** The domain service that issues and manages Kerberos tickets. It runs on domain controllers.
- **Authentication Service (AS):** The KDC component involved in the initial authentication exchange and the issuance of a Ticket-Granting Ticket.
- **Ticket-Granting Ticket (TGT):** A ticket obtained during initial domain authentication. It can be presented to the Ticket-Granting Service to request service tickets without entering the user's password for every resource.
- **Ticket-Granting Service (TGS):** The KDC component that issues service tickets for access to network services.
- **Service Ticket:** A ticket used by a client to authenticate to a particular service, such as a file server or web service.

### 3. How Kerberos Authentication Works

At a high level, a domain user first authenticates with the KDC and receives a TGT. When the user needs to access a network service, the client presents the TGT to the KDC and requests a service ticket for that service. The client then presents the service ticket to the target service to establish the authenticated connection.

This ticket-based process reduces the need to send the user's password to each service and supports mutual authentication in appropriate Kerberos exchanges.

### 4. Kerberos Policy in Active Directory

Kerberos policy settings control ticket lifetimes and certain authentication behaviors in an Active Directory domain. In this lab, the settings are reviewed under:

```text
Computer Configuration
  → Policies
    → Windows Settings
      → Security Settings
        → Account Policies
          → Kerberos Policy
```

The Default Domain Policy contains the domain Kerberos policy settings used in this exercise.

### 5. Kerberos Policy Settings

The following settings were reviewed in this lab:

| Policy | Default Value | Lab Configuration |
|---|---:|---:|
| Enforce user logon restrictions | Enabled | Enabled |
| Maximum lifetime for service ticket | 600 minutes (10 hours) | **480 minutes (8 hours)** |
| Maximum lifetime for user ticket | 10 hours | **8 hours** |
| Maximum lifetime for user ticket renewal | 7 days | 7 days |
| Maximum tolerance for computer clock synchronization | 5 minutes | 5 minutes |

**Enforce user logon restrictions** determines whether the KDC checks account restrictions when a user requests a service ticket.

**Maximum lifetime for service ticket** controls how long a service ticket can remain valid before a new ticket is required.

**Maximum lifetime for user ticket** controls the maximum lifetime of a user's Ticket-Granting Ticket (TGT).

**Maximum lifetime for user ticket renewal** defines the period during which a TGT can be renewed without requiring the user to authenticate again.

**Maximum tolerance for computer clock synchronization** specifies the permitted time difference between the clocks of computers involved in Kerberos authentication. Kerberos relies on synchronized clocks to help prevent replay attacks.

The Explain tab in the policy properties provides additional information about each setting. It was reviewed for all five policies during this lab.

### 6. Viewing Kerberos Tickets with Klist

The `klist` command displays cached Kerberos tickets for the current logon session. Its output can include the client and server principals, ticket flags, start time, end time, and renewal information.

In this lab, `klist` was used before and after the Group Policy change to inspect the ticket information on DC-01. The displayed ticket times after the policy refresh and restart were consistent with the configured 8-hour ticket lifetime.

The command is a useful inspection tool, but it displays ticket cache information rather than directly reporting the configured Group Policy values. Existing tickets may continue to reflect the lifetime they were issued with; newly issued tickets are the appropriate evidence for a changed lifetime.

### 7. Refreshing Group Policy

Windows computers periodically process Group Policy. Administrators can request an immediate refresh by running:

```cmd
gpupdate /force
```

This command forces a refresh of both computer and user policy settings. A restart or sign-out may be required for certain settings or to establish a fresh logon session. In this lab, DC-01 was restarted after the policy refresh, and `klist` was run again to inspect the resulting ticket information.

## ⚙️ Lab Configuration

### Step 1 — Open Group Policy Management on DC-01

1. Sign in to `DC-01`.
2. Open **Server Manager**.
3. Select **Tools → Group Policy Management**.
4. Expand the forest and the `example.com` domain.
5. Right-click **Default Domain Policy**.
6. Select **Edit** to open the Group Policy Management Editor.

**📸 Screenshot 1 — Default Domain Policy opened in Group Policy Management**

![Default Domain Policy opened in Group Policy Management](screenshots/Screenshot%20(1).png)

### Step 2 — Open the Kerberos Policy Settings

1. In the Group Policy Management Editor, navigate to:

   ```text
   Computer Configuration
     → Policies
       → Windows Settings
         → Security Settings
           → Account Policies
             → Kerberos Policy
   ```

2. Review the five Kerberos policy settings displayed in the right pane.
3. Open each setting and review its **Explain** tab to understand its purpose.

**📸 Screenshot 2 — Kerberos Policy settings in the Default Domain Policy**

![Kerberos Policy settings displayed in Group Policy Management Editor](screenshots/Screenshot%20(2).png)

### Step 3 — Review and Configure the Service Ticket Lifetime

1. Double-click **Enforce user logon restrictions**.
2. Confirm that the setting is **Enabled**.
3. Leave it enabled, review the **Explain** tab, and close the properties window.
4. Double-click **Maximum lifetime for service ticket**.
5. Review the default value of **600 minutes (10 hours)**.
6. Change the value to **480 minutes (8 hours)**.
7. Open the **Explain** tab and review the policy description.
8. Click **Apply**, then **OK**.

### Step 4 — Configure the User Ticket Lifetime

1. Double-click **Maximum lifetime for user ticket**.
2. Review the default value of **10 hours**.
3. Change the value to **8 hours**.
4. Open the **Explain** tab and review the policy description.
5. Click **Apply**, then **OK**.

### Step 5 — Review the Remaining Kerberos Policy Defaults

1. Double-click **Maximum lifetime for user ticket renewal**.
2. Confirm that the value is **7 days**.
3. Leave the default unchanged, review the **Explain** tab, and click **OK**.
4. Double-click **Maximum tolerance for computer clock synchronization**.
5. Confirm that the value is **5 minutes**.
6. Leave the default unchanged, review the **Explain** tab, and click **OK**.
7. Close the Group Policy Management Editor.

**📸 Screenshot 3 — Kerberos ticket lifetime settings configured to 8 hours**

![Maximum service ticket and user ticket lifetimes configured to 8 hours](screenshots/Screenshot%20(13).png)

### Step 6 — Inspect Existing Kerberos Tickets

1. On `DC-01`, open **Command Prompt**.
2. Run:

   ```cmd
   klist
   ```

3. Review the Kerberos ticket information currently cached for the session.
4. This initial output provides a before-change reference for comparison.

### Step 7 — Refresh Group Policy and Restart DC-01

1. In Command Prompt, run:

   ```cmd
   gpupdate /force
   ```

2. Wait for the Group Policy update to complete.
3. Restart `DC-01`.
4. Sign in again after the server restarts.

### Step 8 — Verify Kerberos Ticket Information

1. Open **Command Prompt** on `DC-01`.
2. Run:

   ```cmd
   klist
   ```

3. Review the displayed ticket information and its time values.
4. Compare the output with the earlier `klist` result.
5. Confirm that the displayed ticket lifetime is consistent with the configured **8-hour** policy.

**📸 Screenshot 4 — Kerberos ticket information displayed by klist after the policy update and restart**

![Kerberos ticket information displayed by klist after the policy update](screenshots/Screenshot%20(17).png)

## 🔎 Verification

- Confirm that the **Default Domain Policy** was opened from Group Policy Management on DC-01.
- Confirm that the Kerberos Policy settings were reviewed under **Computer Configuration → Policies → Windows Settings → Security Settings → Account Policies → Kerberos Policy**.
- Confirm that **Enforce user logon restrictions** remained **Enabled**.
- Confirm that **Maximum lifetime for service ticket** was changed from **600 minutes (10 hours)** to **480 minutes (8 hours)**.
- Confirm that **Maximum lifetime for user ticket** was changed from **10 hours** to **8 hours**.
- Confirm that **Maximum lifetime for user ticket renewal** remained at **7 days**.
- Confirm that **Maximum tolerance for computer clock synchronization** remained at **5 minutes**.
- Confirm that the Explain tab was reviewed for each Kerberos policy setting.
- Confirm that `klist` was run before the policy refresh to inspect the existing ticket information.
- Confirm that `gpupdate /force` was executed on DC-01.
- Confirm that DC-01 was restarted after the Group Policy update.
- Confirm that `klist` was run again after the restart and displayed ticket timing consistent with the configured 8-hour lifetime.

## ⚠️ Important Notes

- Kerberos policy settings are configured in the **Default Domain Policy** under **Computer Configuration**.
- The service ticket lifetime and user ticket (TGT) lifetime are separate settings.
- The user ticket renewal lifetime and computer clock synchronization tolerance were reviewed but intentionally left at their defaults.
- The `klist` command displays cached ticket details; it does not display the configured Group Policy values themselves.
- A ticket that was issued before a policy change may retain its original end time. A newly issued ticket should be inspected when verifying the effect of a changed ticket lifetime.
- Kerberos authentication depends on appropriate time synchronization between domain computers. The default five-minute clock tolerance was retained in this lab.
- The values configured here are for this isolated learning environment. Production Kerberos policy changes should be planned and tested against organizational authentication requirements.

## 🎯 Expected Result

The Default Domain Policy on DC-01 contains the reviewed Kerberos settings. The maximum lifetime for service tickets is configured as **480 minutes (8 hours)**, and the maximum lifetime for user tickets is configured as **8 hours**. User ticket renewal remains at **7 days**, computer clock synchronization tolerance remains at **5 minutes**, and user logon restrictions remain enabled.

After running `gpupdate /force` and restarting DC-01, the `klist` command displays Kerberos ticket information consistent with the configured 8-hour lifetime.

## 🌍 Real-World Use Case

Organizations use Kerberos policy to manage the lifetime and renewal behavior of authentication tickets across an Active Directory domain. Appropriate ticket lifetimes help balance security requirements, authentication performance, and user experience.

For example, administrators may review ticket lifetimes when designing domain authentication policies, responding to security requirements, or troubleshooting ticket expiration and renewal behavior. Clock synchronization is also important because significant time differences between domain computers can cause Kerberos authentication failures.

## 📌 Outcome

Reviewed all five Kerberos policy settings in the Default Domain Policy on DC-01. Retained **Enforce user logon restrictions** as Enabled, changed the maximum service ticket lifetime from 10 hours to 8 hours, and changed the maximum user ticket lifetime from 10 hours to 8 hours. Left the ticket renewal lifetime at 7 days and clock synchronization tolerance at 5 minutes. Refreshed Group Policy with `gpupdate /force`, restarted DC-01, and used `klist` to inspect the ticket information after the update.

## 🙏 Acknowledgment

This lab is part of my Active Directory homelab learning journey. Thanks for taking the time to review my documentation.

## ✍️ Author's Note

This exercise demonstrates how Kerberos ticket lifetimes are managed through domain Group Policy. Reviewing the Explain tab helped clarify the purpose of each policy, while comparing `klist` output before and after the update provided a practical way to inspect Kerberos ticket information.

## ✅ Closing

The Kerberos policy configuration was completed on DC-01. The service ticket and user ticket lifetimes were set to 8 hours, the remaining policy settings were retained at their defaults, and the resulting Kerberos ticket information was inspected using `klist`.
