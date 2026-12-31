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

**📸 Server Manager — Local Server overview**

![Server Manager Local Server overview](Screenshots/Screenshot%20(1).png)

**📸 Task Manager — CPU performance and uptime**

![Task Manager CPU performance](Screenshots/Screenshot%20(2).png)

**📸 Task Manager — Memory utilization**

![Task Manager Memory performance](Screenshots/Screenshot%20(3).png)


**📸 File Explorer — Available drives**

![Available drives in This PC](Screenshots/Screenshot%20(5).png)






**📸 Event Viewer — Windows log inspection**

![Event Viewer inspection](Screenshots/Screenshot%20(11).png)


**Observation:** The server's local information, CPU and memory activity, Ethernet activity, available drives, selected domain-controller services, and event logs were reviewed. This was an inspection-only assessment; no critical service was stopped or reconfigured.

#### Step 2 — Review Windows Update and Patch Status

1. Open **Settings → Update & Security → Windows Update** on the system being reviewed.
2. Inspect the displayed update status.
3. Open **View update history** to review the updates recorded on the system.
4. Record whether an online update check can be completed. Do not report an online scan as successful when the server cannot reach its update source.

**📸 Windows Update — Current update status**

![Windows Update status](Screenshots/Screenshot%20(13).png)

**📸 Windows Update — Update history**

![Windows Update history](Screenshots/Screenshot%20(14).png)


**Observation:** Windows Update and the available update history were reviewed. DC-01 did not have internet connectivity during this exercise, so an online update check could not be completed. No update installation is claimed as part of this step.

#### Step 3 — Review Disk Layout and Check the C: Drive

1. Open **Server Manager → Tools → Computer Management** and select **Disk Management**.
2. Inspect the available disks, partitions, volumes, and their displayed status.
3. Open **File Explorer → This PC** and right-click the `C:` drive.
4. Select **Properties → Tools**.
5. Under **Error checking**, select **Check** and follow the on-screen instructions.
6. Review the result after the check completes.

**📸 Disk Management — Disk and volume layout**

![Disk Management layout](Screenshots/Screenshot%20(16).png)


**📸 C: drive — Error-checking result**

![C drive error checking](Screenshots/Screenshot%20(18).png)

**Observation:** Disk 0 and the C: drive were inspected. The drive check completed successfully and reported no errors. No disk configuration or partition changes were made.

### Part 2 — Server Role Migration

#### Step 1 — Understand Why Organizations Migrate Server Roles

Organizations migrate server roles when an existing server or operating-system version no longer meets operational, security, capacity, or support requirements. A migration can also help consolidate infrastructure, replace aging hardware, improve performance, or move a workload to a platform that is supported by the organization.

Common reasons include:

- **Operating-system support:** Move workloads away from an operating system that is approaching or has reached the end of support.
- **Hardware lifecycle:** Replace aging or unreliable hardware while preserving required services and data.
- **Capacity and performance:** Move a role to a server with resources better suited to its workload.
- **Security and compliance:** Adopt a supported platform and updated security capabilities.
- **Infrastructure consolidation:** Reduce server sprawl or reorganize services to simplify administration.

A role migration must be planned around the role's dependencies and the organization's service requirements. The goal is not simply to move files or install a newer operating system; it is to transfer the workload while maintaining service functionality and data integrity.

#### Step 2 — Study Migration Prerequisites and Compatibility

This part covers migration planning and compatibility concepts. The practical environment does not include a separate Windows Server 2012 R2 source domain controller, so no source server or production role is being migrated in this exercise.

Before migrating a server role, administrators must confirm that the source and destination environments meet the technical and operational requirements of the planned migration. A migration should not begin until dependencies, compatibility, recovery options, and the expected service impact are understood. The practical environment does not include a separate Windows Server 2012 R2 source domain controller, so no source server or production role is being migrated in this exercise.

The migration planning and role-specific validation activities will be documented as they are studied and completed.

#### Step 2 — Study Migration Prerequisites and Compatibility

Before migrating a server role, administrators must confirm that the source and destination environments meet the technical and operational requirements of the planned migration. A migration should not begin until dependencies, compatibility, recovery options, and the expected service impact are understood.

**1. Operating-system and migration-path compatibility**

- Identify the exact source and destination Windows Server versions, editions, installation options, and update levels.
- Confirm that the role supports the proposed destination operating system.
- Check Microsoft's supported migration path and role-specific migration documentation. Not every role supports a direct in-place upgrade or the same migration method.
- Review application and management-tool compatibility, including any required versions of .NET, drivers, agents, or administration tools.

**2. Hardware and capacity requirements**

- Confirm that the destination meets the role's CPU, memory, storage, and network requirements.
- Estimate the data and database capacity required, including expected growth and temporary space needed during migration.
- Check storage performance and available capacity rather than considering free space alone.

**3. Network and identity dependencies**

- Document the source and destination server names, IP configuration, DNS settings, firewall rules, and required ports.
- Identify dependencies on Active Directory, DNS, DHCP, certificates, service accounts, permissions, and other servers.
- Confirm that name resolution and network connectivity between the systems are working as required.

**4. Data, configuration, and application readiness**

- Identify the data, role configuration, shares, permissions, scheduled tasks, certificates, and application settings that must be preserved.
- Determine whether the role uses a supported migration tool, export/import process, replication method, or a new installation and reconfiguration approach.
- Check whether clients or applications rely on the existing server name, IP address, share path, or service endpoint.

**5. Backup, rollback, and maintenance planning**

- Take and verify suitable backups before making migration changes.
- Define a maintenance window and communicate expected service impact.
- Prepare a rollback plan that identifies how the organization will restore service if migration validation fails.
- Avoid treating a backup as a rollback plan unless the recovery procedure has been considered and can be carried out.

**6. Active Directory-specific considerations**

For an Active Directory Domain Services migration to Windows Server 2022, administrators must additionally review:

- Domain and forest functional-level requirements and supported domain-controller operating-system combinations.
- Active Directory replication health and the status of SYSVOL and NETLOGON shares.
- DNS configuration, AD-integrated zones, and domain-controller name resolution.
- FSMO role ownership and the planned transfer of roles when appropriate.
- Global Catalog placement, site and subnet configuration, and any application dependencies on the existing domain controller.
- A supported promotion, validation, FSMO transfer, and old-domain-controller demotion sequence.

A new Windows Server 2022 domain controller is normally introduced into the existing domain and allowed to replicate directory data before the older domain controller is retired. The administrator verifies authentication, DNS, replication, and dependent services before proceeding with demotion. The exact procedure must follow the supported Microsoft guidance for the source and destination versions.

**Important:** This is a theory and planning exercise in the current lab. No Windows Server 2012 R2 source machine is available, and no domain-controller migration is being performed. The existing DC-01 will not be altered for this exercise.

**📸 Screenshots:** No screenshots are required for this theory-only step. Screenshots will be added only if a later practical migration-planning or validation activity is actually performed.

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
