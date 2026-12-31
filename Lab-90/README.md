# Lab 90: Server Role Maintenance, Migration, and Troubleshooting

## 🎯 Objective

Review routine Windows Server maintenance activities, understand server-role migration planning, and apply a structured troubleshooting approach. The practical work in this lab is performed on the existing domain controller, DC-01, using safe inspection and verification procedures. Migration concepts are covered without building an additional Windows Server 2012 R2 virtual machine or migrating the production lab domain controller.

## 🖥️ Lab Environment

- 🖥️ **Hypervisor:** VMware Workstation
- 🏢 **Operating System:** Windows Server 2022
- 🌐 **Active Directory Domain:** `example.com`
- 🖥️ **Domain Controller:** `DC-01`
- 🖥️ **Domain Client:** `CLIENT-01`
- 🛠️ **Tools used so far:** Server Manager, Task Manager, File Explorer, Services, Event Viewer, Windows Update, Disk Management, and the Windows drive error-checking interface
- 🌐 **Update connectivity:** Internet access was unavailable on DC-01 during the update-status review

## 📚 Theory — Windows Server Maintenance, Migration, and Troubleshooting

### 1. Windows Server Maintenance

Server maintenance is the regular process of checking a server's operating condition, reviewing updates, monitoring resource usage, verifying storage health, and examining system events. Routine maintenance helps administrators identify potential problems before they affect users or business services.

A maintenance assessment commonly includes:

- Reviewing the server's identity, operating-system information, network configuration, and update status.
- Checking CPU, memory, disk, and network activity.
- Confirming that important infrastructure services are operating.
- Reviewing recent warnings and errors in Event Viewer.
- Checking available disk space and the condition of storage volumes.

An inspection does not require changing server configuration. Administrators should distinguish between observing a service's status and making a change to that service.

### 2. Windows Updates and Patch Management

Windows updates provide security fixes, reliability improvements, and servicing changes. Administrators review update history and current update status to understand the patch state of a server.

In a managed environment, update deployment may be controlled through Windows Update for Business, Windows Server Update Services (WSUS), or another approved patch-management process. Before installing updates, administrators should consider compatibility, maintenance windows, backups, and restart requirements.

A server that cannot reach its configured update source cannot complete an online update check. In that situation, the administrator can still inspect the available update history, but should record the connectivity limitation rather than treating it as a successful online scan.

### 3. Resource Monitoring

CPU, memory, disk, and network utilization provide an overview of server workload and resource availability.

| Resource | What administrators review |
|---|---|
| **CPU** | Utilization, processor speed, and uptime; sustained high utilization may indicate a workload or process requiring investigation. |
| **Memory** | Installed memory, in-use memory, and available memory; consistently low available memory may affect performance. |
| **Disk** | Capacity, active time, and read/write activity; low free space or sustained disk activity may require investigation. |
| **Network** | Send and receive activity; unexpected traffic or connectivity problems may require further analysis. |

Task Manager provides a quick overview of resource activity. More detailed investigation can be performed with Resource Monitor and Performance Monitor when required.

### 4. Windows Services and Infrastructure Dependencies

Windows services provide background functions required by the operating system and installed server roles. On a domain controller, services associated with Active Directory and DNS are particularly important.

Examples include:

- **Active Directory Domain Services (AD DS):** Provides directory services and domain-controller functionality.
- **DNS Server:** Hosts and answers DNS queries for configured DNS zones.
- **Kerberos Key Distribution Center (KDC):** Supports Kerberos authentication.
- **Netlogon:** Supports secure channel operations and domain logon-related functions.
- **Windows Time:** Maintains time synchronization, which is important for Kerberos authentication.

A maintenance review should verify the expected service state without stopping or changing critical services unnecessarily.

### 5. Event Viewer for Maintenance and Investigation

Event Viewer provides access to logs recorded by Windows and installed applications. The Application and System logs are useful starting points when reviewing application behavior, operating-system components, drivers, and services.

Administrators can inspect event levels, timestamps, sources, and descriptions to identify conditions that may require investigation. An event should be interpreted in context; an isolated warning does not automatically mean that a server is unhealthy.

### 6. Server Role Migration Planning

Server-role migration is the planned transfer of a server workload, configuration, or data from a source server to a destination server. Organizations may migrate roles to replace unsupported hardware, move to a newer Windows Server release, improve capacity, or meet operational and security requirements.

A migration plan should consider:

- Source and destination operating-system versions and supported migration paths.
- Role-specific prerequisites and compatibility.
- DNS, IP addressing, firewall rules, service accounts, and dependencies.
- Data and configuration that must be transferred.
- Backups and a tested recovery or rollback plan.
- A validation plan to confirm that the destination server provides the required services.

For an Active Directory Domain Services migration, administrators must plan domain and forest functional-level compatibility, replication health, DNS, SYSVOL, FSMO role placement, and the supported domain-controller promotion and demotion sequence. A domain controller is not migrated by simply copying its files or changing its operating system in place.

This lab discusses an older Windows Server domain controller moving to Windows Server 2022 as a theoretical planning scenario. A separate Windows Server 2012 R2 virtual machine is not required for the current practical exercises.

### 7. Structured Server Troubleshooting

A structured troubleshooting process helps administrators investigate issues without making unnecessary changes.

1. Identify the reported symptom and its scope.
2. Gather information from the affected system and relevant logs.
3. Check related services, network settings, name resolution, and resource usage.
4. Form a likely cause based on the available evidence.
5. Apply only a controlled and reversible corrective action when appropriate.
6. Verify the result and confirm that dependent services remain healthy.
7. Record the symptom, evidence, action, and outcome.

In this lab, troubleshooting exercises must not deliberately damage DC-01, interrupt Active Directory services, or put the existing domain environment at risk.

## ⚙️ Lab Configuration

### Part 1 — Server Maintenance

#### Step 1 — Perform a Server Health Assessment

1. Sign in to `DC-01`.
2. Open **Server Manager → Local Server** and review the server's identity, operating-system information, network configuration, and displayed update status.
3. Open **Task Manager → Performance** and inspect the CPU, Memory, and Ethernet pages.
4. Open **File Explorer → This PC** and review the available drives and free space.
5. Open **Server Manager → Tools → Services**.
6. Inspect the status of the following services without changing their startup type or current state:
   - Active Directory Domain Services
   - DNS Server
   - Kerberos Key Distribution Center
   - Netlogon
   - Windows Time
7. Open **Server Manager → Tools → Event Viewer** and review the relevant Windows logs, including Application and System.
8. Record observations for later maintenance and troubleshooting work.

**📸 Screenshot 1 — Server Manager Local Server overview**

![Server Manager Local Server overview](Screenshots/Screenshot%20(1).png)

**📸 Screenshot 2 — CPU performance and uptime**

![Task Manager CPU performance](Screenshots/Screenshot%20(2).png)

**📸 Screenshot 3 — Memory utilization**

![Task Manager Memory performance](Screenshots/Screenshot%20(3).png)

**📸 Screenshot 4 — Ethernet activity**

![Task Manager Ethernet performance](Screenshots/Screenshot%20(4).png)

**📸 Screenshot 5 — Available drives in This PC**

![Available drives in This PC](Screenshots/Screenshot%20(5).png)

**📸 Screenshot 6 — Active Directory Domain Services status**

![Active Directory Domain Services status](Screenshots/Screenshot%20(6).png)

**📸 Screenshot 7 — DNS service status**

![DNS service status](Screenshots/Screenshot%20(7).png)

**📸 Screenshot 8 — Kerberos Key Distribution Center status**

![Kerberos Key Distribution Center status](Screenshots/Screenshot%20(8).png)

**📸 Screenshot 9 — Netlogon service status**

![Netlogon service status](Screenshots/Screenshot%20(9).png)

**📸 Screenshot 10 — Windows Time service status**

![Windows Time service status](Screenshots/Screenshot%20(10).png)

**📸 Screenshot 11 — Event Viewer inspection**

![Event Viewer inspection](Screenshots/Screenshot%20(11).png)

**📸 Screenshot 12 — Event Viewer log review**

![Event Viewer log review](Screenshots/Screenshot%20(12).png)

**Observation:** The server's local information, CPU and memory activity, Ethernet activity, available drives, selected domain-controller services, and event logs were reviewed. This was an inspection-only assessment; no critical service was stopped or reconfigured.

#### Step 2 — Review Windows Update and Patch Status

1. Open **Settings → Update & Security → Windows Update** on the system being reviewed.
2. Inspect the displayed update status.
3. Open **View update history** to review the updates recorded on the system.
4. Record whether an online update check can be completed. Do not report an online scan as successful when the server cannot reach its update source.

**📸 Screenshot 13 — Windows Update status**

![Windows Update status](Screenshots/Screenshot%20(13).png)

**📸 Screenshot 14 — Windows Update history**

![Windows Update history](Screenshots/Screenshot%20(14).png)

**📸 Screenshot 15 — Windows Update settings review**

![Windows Update settings review](Screenshots/Screenshot%20(15).png)

**Observation:** Windows Update and the available update history were reviewed. DC-01 did not have internet connectivity during this exercise, so an online update check could not be completed. No update installation is claimed as part of this step.

#### Step 3 — Review Disk Layout and Check the C: Drive

1. Open **Server Manager → Tools → Computer Management** and select **Disk Management**.
2. Inspect the available disks, partitions, volumes, and their displayed status.
3. Open **File Explorer → This PC** and right-click the `C:` drive.
4. Select **Properties → Tools**.
5. Under **Error checking**, select **Check** and follow the on-screen instructions.
6. Review the result after the check completes.

**📸 Screenshot 16 — Disk Management layout**

![Disk Management layout](Screenshots/Screenshot%20(16).png)

**📸 Screenshot 17 — C: drive Tools properties**

![C drive Tools properties](Screenshots/Screenshot%20(17).png)

**📸 Screenshot 18 — C: drive error-checking result**

![C drive error checking](Screenshots/Screenshot%20(18).png)

**Observation:** Disk 0 and the C: drive were inspected. The drive check completed successfully and reported no errors. No disk configuration or partition changes were made.

### Part 2 — Server Role Migration

This part begins with migration planning and compatibility concepts. The practical environment does not include a separate Windows Server 2012 R2 source domain controller, so no source server or production role is being migrated in this exercise.

The migration planning and role-specific validation activities will be documented as they are studied and completed.

### Part 3 — Server Troubleshooting

Troubleshooting exercises will use safe observations and controlled, reversible scenarios. No deliberate interruption of AD DS, DNS, or other critical domain-controller services is included.

This part remains pending until the troubleshooting activities are performed and verified.

## 🔎 Verification

- Confirm that the Local Server information on DC-01 was reviewed.
- Confirm that CPU, memory, and Ethernet activity were inspected in Task Manager.
- Confirm that the available drives were reviewed in File Explorer.
- Confirm that the selected domain-controller services were inspected without changing their states.
- Confirm that the relevant Event Viewer logs were reviewed.
- Confirm that Windows Update status and update history were inspected, while recording the lack of internet connectivity on DC-01.
- Confirm that Disk 0 and the C: drive were inspected and that the drive check reported no errors.
- Do not treat the maintenance inspection as proof that every server role, dependency, or domain service has undergone a complete health validation.

## 🎯 Expected Result

The maintenance assessment provides a basic record of DC-01's displayed server information, resource activity, selected service states, event-log observations, update status, and C: drive check result.

The migration section establishes the planning considerations required before moving server roles to a newer Windows Server version. The troubleshooting section will demonstrate a safe, evidence-based process without intentionally disrupting the existing Active Directory environment.

## 🌍 Real-World Use Case

Windows Server administrators routinely review server health, patch status, resource utilization, service availability, and event logs to maintain reliable infrastructure. Before migrating a server role, they assess compatibility and dependencies, prepare backups, define a rollback strategy, and validate the destination environment. A structured troubleshooting process helps resolve incidents while minimizing the risk of causing additional outages.

## 📌 Outcome

Completed an initial maintenance review of DC-01 using built-in graphical tools. Inspected server information, CPU and memory activity, Ethernet activity, available drives, selected Active Directory-related services, and Event Viewer logs. Reviewed Windows Update status and update history while recording that DC-01 had no internet connectivity for an online update check. Inspected Disk 0 and the C: drive; the drive check completed successfully without reporting errors.

Server-role migration planning and the remaining troubleshooting exercises are not yet documented as completed.

## 🙏 Acknowledgment

This lab is part of my Windows Server and Active Directory homelab learning journey. Thanks for taking the time to review my documentation.

## ✍️ Author's Note

The practical maintenance work documented so far is focused on safe inspection and verification. No critical Active Directory services were intentionally stopped, and no migration or disruptive troubleshooting action was performed. The remaining sections will be expanded only after the corresponding activities have been studied and completed.

## ✅ Closing

This lab is in progress. The maintenance assessment is documented, while server-role migration planning and structured troubleshooting remain to be completed.
