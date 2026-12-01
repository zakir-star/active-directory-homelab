# Lab 77: Storage Replica Configuration and Replication Verification

## 🎯 Objective

Install Windows Server Storage Replica on two Windows Server 2022 hosts, prepare matching data and log volumes, validate the proposed replication topology, establish a server-to-server replication partnership, monitor block-level replication, and switch the primary source from NLB-01 to NLB-02 to verify that the replicated data is available on the new primary server.

## 🖥️ Lab Environment

- 🖥️ **Hypervisor:** VMware Workstation
- 🏢 **Operating System:** Windows Server 2022
- ⚖️ **Source Server (initial):** `NLB-01`
- ⚖️ **Destination Server (initial):** `NLB-02`
- 💽 **Data Volume on Both Servers:** `R:\` — 40 GB — `REPL_Data`
- 💽 **Log Volume on Both Servers:** `L:\` — 20 GB — `Log_Data`
- 🗂️ **Source Replication Group:** `SRP01`
- 🗂️ **Destination Replication Group:** `SRP02`
- 📁 **Topology Report Folder on NLB-01:** `C:\storage_replica\`
- 🛠️ **Tools:** Server Manager, Disk Management, Windows PowerShell (Administrator), File Explorer, and Performance Monitor
- 🔁 **Replication Feature:** Windows Server Storage Replica

## 📚 Theory — Storage Replica

### 1. What Is Storage Replica?

Storage Replica is a Windows Server feature that provides block-level replication between volumes on supported servers or clusters. It is designed to support disaster recovery and business continuity by maintaining a replicated copy of selected storage on another system.

Unlike file-based replication, Storage Replica works below the file system. It tracks and transfers changed blocks from the source volume to the destination volume rather than comparing and replicating individual files.

### 2. How Storage Replica Works

A Storage Replica partnership defines which server and volume act as the source and which act as the destination.

- **Source server:** Hosts the active source replication group and accepts normal read/write operations for the replicated data volume.
- **Destination server:** Receives replicated block changes from the source. While it remains the destination, its replicated data volume is not mounted for normal user read/write access.
- **Data volume:** Contains the data protected by replication.
- **Log volume:** Stores write-log data used by Storage Replica to track changes before they are applied to the destination.
- **Replication group:** Defines the data and log volumes participating in replication on a server.
- **Replication partnership:** Connects the source and destination replication groups.

The source and destination require their own storage. The destination data volume is not a simultaneously writable second copy while it is receiving replication.

### 3. Block-Level Replication

Storage Replica replicates changes at the block level. When data is written to the source volume, Storage Replica records the write in its log and transfers the corresponding changed blocks to the destination.

This approach is independent of individual file names and folder structures. Applications and file systems can continue using the source volume while Storage Replica handles the underlying block changes.

### 4. Synchronous and Asynchronous Replication

Storage Replica supports two replication modes:

**Synchronous replication**

- The source write is not acknowledged to the application until the write has been safely received by the destination side.
- It is designed to provide zero data loss for acknowledged writes in supported failure scenarios.
- It requires a reliable, low-latency network connection and sufficient bandwidth.
- Network latency can affect application write performance.

**Asynchronous replication**

- The source does not wait for the destination to acknowledge every write before acknowledging the application.
- The destination can temporarily lag behind the source.
- It is suitable for longer-distance replication where synchronous latency would be impractical.
- Some recent changes may not have reached the destination when a failure occurs.

The replication mode and network requirements should be selected according to the recovery point objective, recovery time objective, workload, and distance between sites.

### 5. Data Volumes and Log Volumes

Storage Replica uses separate data and log volumes.

- **Data volume:** Holds the actual content being replicated.
- **Log volume:** Records write operations so Storage Replica can track and transfer changes reliably.

The data and log volumes should be planned specifically for replication. The two partners need corresponding volumes with matching capacities and compatible sector sizes. Log storage should be reliable and fast enough for the write workload.

In this lab, each server uses a 40 GB data volume labeled `REPL_Data` and a 20 GB log volume labeled `Log_Data`. Both data volumes use drive letter `R:\`, and both log volumes use drive letter `L:\`.

### 6. Storage Replica Deployment Topologies

Storage Replica supports several deployment designs:

- **Server-to-server:** Two independent servers replicate data volumes between their own local storage.
- **Cluster-to-cluster:** One failover cluster replicates storage to another failover cluster.
- **Stretch cluster:** A single failover cluster spans two sites, with Storage Replica maintaining replicated storage between them.

This lab demonstrates a server-to-server partnership between NLB-01 and NLB-02.

### 7. Storage Replica and Failover

Storage Replica maintains the destination copy, but the destination volume does not become a normal writable data volume merely because replication is configured. A planned role switch changes which server is the source and which is the destination.

In this lab, NLB-01 initially acts as the primary source. After the partnership is switched, NLB-02 becomes the new source and NLB-01 becomes the destination. The volume that is not currently primary appears unavailable for normal access in File Explorer.

A production recovery plan must also account for applications, services, client access, DNS, and the process for bringing workloads online. Storage Replica alone is not a complete application failover solution.

### 8. Storage Replica vs. DFS Replication

| Storage Replica | DFS Replication |
|---|---|
| Replicates at the block level | Replicates files and folders |
| Replicates volume changes | Replicates changes within configured replicated folders |
| Uses dedicated data and log volumes | Uses replicated folders and replication staging |
| Supports synchronous and asynchronous modes | Uses scheduled or continuous file replication |
| Destination volume is not normally available for user writes while it is the replication destination | Replicated folders can be accessed on replication members, subject to permissions and configuration |

Lab 68 covered DFS Replication. This lab covers Storage Replica, which uses a different replication method and configuration.

### 9. Storage Replica Is Not a Backup

Storage Replica maintains a replicated copy of volume changes; it does not provide independent historical versions of files. Accidental deletion, corruption, or unwanted changes on the source can also be replicated to the destination.

Storage Replica must therefore be used alongside an independent backup and recovery strategy. Backups should be stored separately and periodically tested.

### 10. Useful PowerShell Commands

| Command | Purpose |
|---|---|
| `Get-WindowsFeature -Name Storage-Replica` | Checks whether the Storage Replica feature is installed |
| `Install-WindowsFeature -Name Storage-Replica` | Installs the Storage Replica feature |
| `Test-SRTopology` | Evaluates a proposed replication topology and generates a report |
| `New-SRPartnership` | Creates a replication partnership between two replication groups |
| `Get-SRGroup` | Displays Storage Replica groups and their primary status |
| `Get-SRPartnership` | Displays configured replication partnerships |
| `Set-SRPartnership` | Changes the source server in an existing partnership |

## ⚙️ Lab Configuration

### Step 1 — Add and Prepare the Virtual Disks on NLB-01

1. Open VMware Workstation and select the `NLB-01` virtual machine.
2. Open the virtual machine settings and add two new virtual hard disks:
   - One 40 GB virtual hard disk for replicated data.
   - One 20 GB virtual hard disk for Storage Replica logs.
3. Start `NLB-01`.
4. Open **Disk Management**.
5. Initialize both new disks using the **GPT** partition style.
6. Create and format a volume on the 40 GB disk:
   - Assign drive letter `R:\`.
   - Set the volume label to `REPL_Data`.
7. Create and format a volume on the 20 GB disk:
   - Assign drive letter `L:\`.
   - Set the volume label to `Log_Data`.
8. Confirm that both formatted volumes appear in Disk Management and File Explorer.

**📸 Screenshot 1 — NLB-01 data and log disks initialized, formatted, and assigned drive letters**

![NLB-01 data and log disks initialized, formatted, and assigned drive letters](screenshots/Screenshot%20(1).png)

### Step 2 — Add and Prepare the Virtual Disks on NLB-02

1. Open the `NLB-02` virtual machine settings in VMware Workstation.
2. Add two new virtual hard disks:
   - One 40 GB virtual hard disk for replicated data.
   - One 20 GB virtual hard disk for Storage Replica logs.
3. Start `NLB-02`.
4. Open **Disk Management**.
5. Initialize both new disks using the **GPT** partition style.
6. Create and format the volume on the 40 GB disk:
   - Assign drive letter `R:\`.
   - Set the volume label to `REPL_Data`.
7. Create and format the volume on the 20 GB disk:
   - Assign drive letter `L:\`.
   - Set the volume label to `Log_Data`.
8. Confirm that both volumes are visible in Disk Management and File Explorer.

**📸 Screenshot 2 — NLB-02 data and log disks initialized, formatted, and assigned drive letters**

![NLB-02 data and log disks initialized, formatted, and assigned drive letters](screenshots/Screenshot%20(2).png)

### Step 3 — Install Storage Replica on Both Servers

1. Sign in to `NLB-01`.
2. Open **Server Manager → Manage → Add Roles and Features**.
3. Continue through the wizard to the **Features** page.
4. Select **Storage Replica** and complete the installation.
5. Repeat the same installation on `NLB-02`.
6. Restart both servers manually after the feature installation completes.
7. Sign in again and confirm that both servers have restarted.

**📸 Screenshot 3 — Storage Replica feature installed on NLB-01 and NLB-02**

![Storage Replica feature installed on NLB-01 and NLB-02](screenshots/Screenshot%20(3).png)

### Step 4 — Create a Folder for the Topology Report on NLB-01

1. Sign in to `NLB-01`.
2. Open **Windows PowerShell** as Administrator.
3. Enter the following command to move to the root of the C: drive:

   ```powershell
   cd\
   ```

4. Create a folder named `storage_replica`:

   ```powershell
   mkdir storage_replica
   ```

5. Confirm that the folder is created at `C:\storage_replica\`.

### Step 5 — Test the Storage Replica Topology

1. In the elevated PowerShell window on `NLB-01`, run the following command:

   ```powershell
   Test-SRTopology -SourceComputerName NLB-01 -SourceVolumeName R: -SourceLogVolume L: -DestinationComputerName NLB-02 -DestinationVolumeName R: -DestinationLogVolumeName L: -DurationInMinutes 5 -ResultPath C:\storage_replica\
   ```

2. Wait for the topology test to finish.
3. Open **File Explorer → This PC → Local Disk (C:) → storage_replica**.
4. Locate the generated `TestSrTopologyReport` report and open it.
5. Review the report and its results. Three warnings were displayed during this test; they were reviewed and left unchanged for this lab.
6. The topology report is a validation aid. Review warnings carefully in a production deployment rather than automatically ignoring them.

**📸 Screenshot 4 — Test-SRTopology report generated on NLB-01**

![Test-SRTopology report generated on NLB-01](screenshots/Screenshot%20(4).png)

### Step 6 — Create the Storage Replica Partnership

1. Return to the elevated PowerShell window on `NLB-01`.
2. Run the following command to create the partnership between NLB-01 and NLB-02:

   ```powershell
   New-SRPartnership -SourceComputerName NLB-01 -SourceRGName SRP01 -SourceVolumeName R: -SourceLogVolumeName L: -DestinationComputerName NLB-02 -DestinationRGName SRP02 -DestinationVolumeName R: -DestinationLogVolumeName L:
   ```

3. Wait for the command to complete.
4. Check the replication group on the destination server:

   ```powershell
   Get-SRGroup -ComputerName NLB-02
   ```

5. Confirm that NLB-02 is not the primary server at this stage.
6. Check the replication group on the initial source server:

   ```powershell
   Get-SRGroup -ComputerName NLB-01
   ```

7. Confirm that the output identifies NLB-01 as the primary server with `IsPrimary` set to `True`.
8. Open **File Explorer → This PC** on NLB-01 and observe that the `Log_Data (L:)` volume is consuming space as Storage Replica records and processes replication log data.

**📸 Screenshot 5 — Storage Replica partnership and primary status on NLB-01 and NLB-02**

![Storage Replica partnership and primary status on NLB-01 and NLB-02](screenshots/Screenshot%20(5).png)

### Step 7 — Monitor Replication Using Performance Monitor

1. On `NLB-01`, open **Performance Monitor**.
2. Select **Performance Monitor** in the left pane.
3. Click the **Add (+)** button.
4. Locate and select **Storage Replica Statistics**.
5. Click **Add**, then click **OK**.
6. Change the graph display from **Line** to **Report**.
7. Open File Explorer and navigate to:

   ```text
   C:\Program Files (x86)
   ```

8. Select and copy the contents of the folder.
9. Open the `REPL_Data (R:)` volume and paste the copied contents into the volume.
10. Return to Performance Monitor.
11. Observe the Storage Replica Statistics report and the increasing **Total** values while the data is being replicated.

**📸 Screenshot 6 — Storage Replica Statistics in Report view while data is replicating**

![Storage Replica Statistics in Report view while data is replicating](screenshots/Screenshot%20(6).png)

### Step 8 — Verify the Replicated Data on NLB-02

1. Sign in to `NLB-02`.
2. Open **File Explorer → This PC**.
3. Observe that the `Log_Data (L:)` volume has consumed storage; during this check, approximately **11.9 GB free** remained on the 20 GB log volume.
4. Observe that the `REPL_Data (R:)` volume is unavailable for normal access while NLB-02 is still the destination and is not the primary source.
5. Do not attempt to write to the destination data volume while it is in the destination role.

### Step 9 — Switch the Primary Source to NLB-02

1. On `NLB-02`, open **Windows PowerShell** as Administrator.
2. Enter the following command to move to the root of the C: drive:

   ```powershell
   cd\
   ```

3. Run the following command to change the source server of the existing partnership to NLB-02:

   ```powershell
   Set-SRPartnership -NewSourceComputerName NLB-02 -SourceRGName SRP02 -DestinationComputerName NLB-01 -DestinationRGName SRP01
   ```

4. When PowerShell asks for confirmation, enter `Y` and press **Enter**.
5. Wait for the command to complete.
6. Run the following command to inspect the Storage Replica group:

   ```powershell
   Get-SRGroup
   ```

7. Confirm that NLB-02 now shows `IsPrimary` as `True`.

**📸 Screenshot 7 — Set-SRPartnership command and NLB-02 showing IsPrimary True**

![Set-SRPartnership command and NLB-02 showing IsPrimary True](screenshots/Screenshot%20(7).png)

### Step 10 — Verify the Replicated Data After the Role Switch

1. On `NLB-02`, open **File Explorer → This PC**.
2. Open the `REPL_Data (R:)` volume.
3. Confirm that the folders and files copied from `C:\Program Files (x86)` on NLB-01 are now visible on NLB-02.
4. Return to `NLB-01` and open **File Explorer → This PC**.
5. Observe that the `REPL_Data (R:)` volume on NLB-01 is now unavailable for normal access because NLB-01 is no longer the primary source.
6. These observations verify the role switch and the availability of the replicated data on NLB-02.

**📸 Screenshot 8 — Replicated folders visible on NLB-02 and the former source volume unavailable on NLB-01**

![Replicated folders visible on NLB-02 and the former source volume unavailable on NLB-01](screenshots/Screenshot%20(8).png)

## 🔎 Verification

- Confirm that both NLB-01 and NLB-02 have a 40 GB `REPL_Data` volume assigned to `R:\`.
- Confirm that both servers have a 20 GB `Log_Data` volume assigned to `L:\`.
- Confirm that all four data and log disks were initialized using GPT and formatted.
- Confirm that the Storage Replica feature is installed on both servers and that both were restarted after installation.
- Confirm that `Test-SRTopology` generated the report in `C:\storage_replica\` on NLB-01.
- Confirm that the topology report displayed three warnings, which were reviewed during the lab.
- Confirm that the partnership was created between replication groups `SRP01` and `SRP02`.
- Confirm that NLB-01 was initially primary and NLB-02 was initially the destination.
- Confirm that Performance Monitor displayed Storage Replica Statistics and that the Total values increased while the test data was copied to R: on NLB-01.
- Confirm that the replicated folders became visible on NLB-02 after switching the primary source.
- Confirm that NLB-02 showed `IsPrimary` as `True` after the role switch.
- Confirm that the R: volume on NLB-01 was unavailable for normal access after NLB-02 became primary.

## ⚠️ Important Notes

- The two servers were configured with matching data and log volume sizes and drive letters: R: for data and L: for logs.
- The volume labels were `REPL_Data` and `Log_Data` on both servers.
- The topology report displayed three warnings. They were reviewed and ignored for this lab; the warning details should be assessed before using a similar configuration in production.
- The source data used for the replication demonstration was copied from `C:\Program Files (x86)` on NLB-01 into the `REPL_Data (R:)` volume. This was a lab test dataset, not a production application workload.
- The approximately 11.9 GB of free space observed on NLB-02's 20 GB Log_Data volume was the value seen during the lab; log consumption varies with workload and replication activity.
- The destination data volume is not normally accessible for user writes while it is in the destination role. Its unavailability in File Explorer is expected for this configuration.
- The role switch changed the primary source to NLB-02. This lab verified that the replicated folders were visible on NLB-02 and that NLB-01's former source volume became unavailable for normal access.
- This exercise demonstrates Storage Replica setup, replication monitoring, and a source-role switch in a homelab. It is not a complete production disaster-recovery or application failover test.
- Storage Replica is not a backup. Maintain independent backups of important data.

## 🎯 Expected Result

Storage Replica is installed on NLB-01 and NLB-02. Both servers have matching GPT data and log volumes. A topology report is generated, a server-to-server partnership is created between SRP01 and SRP02, and replication activity is observed in Performance Monitor while test data is copied to the source data volume. NLB-01 is initially primary. After the partnership is switched, NLB-02 becomes primary, the replicated folders are visible on its R: volume, and the former source volume on NLB-01 is unavailable for normal access.

## 🌍 Real-World Use Case

An organization may maintain two Windows Server systems in separate server rooms or sites to protect important file or application data. Storage Replica can replicate block-level changes from a source volume to a destination volume, helping the organization maintain a copy of its data for disaster recovery. When a planned role switch or recovery is required, administrators can make the destination the new source and then bring the required workloads online through a separately designed recovery procedure.

In production, administrators must validate supported hardware and Windows Server editions, storage layout, network bandwidth and latency, monitoring, application recovery, and independent backups before relying on Storage Replica.

## 📌 Outcome

Installed Storage Replica on NLB-01 and NLB-02, prepared matching 40 GB data volumes and 20 GB log volumes, and generated a topology report using `Test-SRTopology`. Created the SRP01-to-SRP02 replication partnership with NLB-01 as the initial primary source. Monitored replication activity in Performance Monitor while copying the contents of `C:\Program Files (x86)` to NLB-01's `REPL_Data (R:)` volume. Switched the primary source to NLB-02 using `Set-SRPartnership`, verified `IsPrimary` as `True`, and confirmed that the replicated folders were visible on NLB-02 while the former source volume on NLB-01 was unavailable for normal access.

## 🙏 Acknowledgment

This lab is part of my Windows Server and Active Directory homelab learning journey. Thanks for taking the time to review my documentation.

## ✍️ Author's Note

This lab provided practical experience with Windows Server Storage Replica, from preparing separate data and log volumes to validating a topology, creating a replication partnership, and monitoring replication activity. Switching the primary source helped demonstrate the difference between the active source volume and the destination volume.

The test used copied program files as sample data in an isolated homelab. The three warnings in the topology report were reviewed and left unchanged for this exercise; they should not be assumed acceptable for a production deployment without investigating their details.

## ✅ Closing

Storage Replica was configured between NLB-01 and NLB-02. The lab demonstrated block-level replication, monitoring through Performance Monitor, and changing the primary source from NLB-01 to NLB-02. The replicated folders were verified on the new primary server, completing the practical Storage Replica exercise.

---
