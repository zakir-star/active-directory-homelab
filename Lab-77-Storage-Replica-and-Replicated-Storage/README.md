# Lab 77: Storage Replica and Replicated Storage

## 🎯 Objective

Understand Windows Server Storage Replica, its role in high availability and disaster recovery, how block-level replication works, the difference between synchronous and asynchronous replication, its supported deployment topologies, and the infrastructure required for a supported implementation.

This is a theory and planning lab. A live Storage Replica partnership is not configured or tested in this exercise.

## 🖥️ Lab Environment

- 🖥️ **Hypervisor:** VMware Workstation
- 🏢 **Operating System Reference:** Windows Server 2022
- 🌐 **Active Directory Domain Reference:** `example.com`
- 🖥️ **Existing Domain Controllers:** `DC-01` and `DC-02`
- ⚖️ **Related High Availability Lab:** Lab 73 — Windows Server Failover Clustering
- 🔗 **Related File Replication Lab:** Lab 68 — DFS Replication
- 💾 **Storage Replica Role/Feature:** Storage Replica
- 📚 **Lab Scope:** Theory, architecture, prerequisites, supported configurations, and deployment considerations
- ⚠️ **Practical Status:** No Storage Replica partnership, data volume, or log volume was configured for this lab

## 📚 Theory — Storage Replica

### 1. What Is Storage Replica?

Storage Replica is a Windows Server feature that replicates volumes between servers or clusters for disaster recovery and business continuity. It operates at the block level, below the file system, and transfers changed blocks from a source volume to a destination volume.

Unlike file-based replication, Storage Replica does not need to interpret individual files to replicate changes. It replicates changes made to the protected volume, including changes from applications and file systems.

Storage Replica uses SMB 3 for network transport and supports synchronous and asynchronous replication.

### 2. Why Is Storage Replica Used?

A server or storage failure can make important data unavailable. Keeping a replicated copy on another server or at another site can help an organization recover from a failure or planned maintenance.

Storage Replica can be used to:

- Maintain a replicated copy of a data volume on another server.
- Protect data across separate racks, buildings, or sites.
- Support disaster-recovery planning.
- Replicate storage between two failover clusters.
- Support planned workload movement when combined with an appropriate failover and recovery procedure.

Storage Replica is a replication technology, not a complete application failover solution by itself. Administrators must plan how workloads, services, names, and clients will move to the destination after a failure.

### 3. How Storage Replica Works

A Storage Replica partnership establishes a replication relationship between a source and a destination.

- **Source:** The volume that accepts normal read/write operations and sends changed blocks to the destination.
- **Destination:** The replicated volume that receives changes from the source. While it is the replication destination, it is not available for normal user write access.
- **Data volume:** The volume containing the data being replicated.
- **Log volume:** A separate volume used by Storage Replica to record write operations before they are applied to the destination.
- **Replication partnership:** The relationship that defines the source and destination replication configuration.

The destination volume is not a second, simultaneously writable copy. Storage Replica protects the data by keeping the destination synchronized with the source according to the selected replication mode.

### 4. Synchronous Replication

In synchronous replication, a write operation is acknowledged to the application only after the data has been written to the source and the corresponding write has been safely received by the destination side.

This design is intended to provide zero data loss for acknowledged writes during supported failure scenarios, provided the synchronous replication requirements are met.

Key points:

- Both sites participate in each acknowledged write.
- It requires a low-latency network connection.
- Microsoft recommends an average round-trip latency of 5 milliseconds or less.
- The network must have enough bandwidth for the write workload.
- It is generally suited to nearby locations with a reliable, low-latency connection.

Synchronous replication can affect application write latency because the write must be acknowledged by the destination before completion.

### 5. Asynchronous Replication

In asynchronous replication, the source does not wait for the destination to acknowledge every write before acknowledging the application.

Key points:

- Changes are transferred to the destination continuously, but the destination can temporarily lag behind the source.
- It can be used across longer distances and higher-latency network connections.
- The destination may not contain the latest acknowledged source changes at the moment of a failure.
- The amount of potential data loss depends on replication lag and the failure scenario.

Asynchronous replication can be useful for disaster recovery between geographically separated locations where synchronous replication would introduce unacceptable latency.

### 6. Storage Replica Transport and Security

Storage Replica uses SMB 3 as its network transport. SMB capabilities such as Multichannel and SMB Direct can be used when the network adapters and infrastructure support them.

Relevant points include:

- TCP/IP connectivity is required between replication partners.
- SMB replication normally uses TCP port 445. TCP port 5445 is required when using iWARP-based SMB Direct; the required ports depend on the selected network configuration.
- SMB signing and encryption capabilities help protect data in transit.
- RDMA-capable networking can improve throughput and reduce latency when supported by the hardware and configuration.
- Firewall rules and name resolution must allow the required communication between replication partners.

The actual network design must be validated against the selected Storage Replica topology and Windows Server version.

### 7. Storage Replica Deployment Configurations

Storage Replica supports several deployment configurations.

**1. Server-to-Server**

Two independent servers replicate data volumes between them. Each server has its own storage, and the source server replicates to the destination server.

This is a useful introductory topology for understanding Storage Replica without first creating a failover cluster.

**2. Cluster-to-Cluster**

One failover cluster replicates its storage to another failover cluster. This design can protect workloads hosted on a cluster by maintaining replicated storage at a separate cluster.

**3. Stretch Cluster**

A single failover cluster spans two physical sites. Storage Replica keeps the storage at the two sites synchronized, and the cluster can coordinate workload availability across the sites.

The appropriate topology depends on the organization's availability goals, network, storage design, and recovery requirements.

### 8. Storage Replica Prerequisites

A supported implementation requires careful planning of the operating system, storage, and network.

**Operating system and domain**

- An Active Directory Domain Services forest is required for the documented Windows Server deployment scenarios.
- Windows Server editions must support the intended Storage Replica configuration.
- The servers must be able to communicate with one another and have the required updates and management components.

**Storage**

- Each replication partner requires its own storage; the source and destination data storage must not be the same shared writable volume.
- Provide separate volumes for replicated data and Storage Replica logs.
- Data and log disks must be initialized using GPT.
- Paired data volumes must have matching sizes, and paired log volumes must have matching sizes.
- Corresponding disks must use compatible, matching sector sizes.
- The replicated data must not be placed on the volume containing the Windows operating system.
- Log storage should be fast, preferably SSD or faster, and must not be used for unrelated workloads.
- The log volume must be sized for the write workload and retention requirements; Microsoft's current deployment guidance specifies a minimum of 10 GB.

**Network**

- Provide reliable bidirectional connectivity between the replication partners.
- Ensure sufficient bandwidth for the workload's write I/O.
- Synchronous replication requires very low latency; Microsoft's guidance recommends an average round-trip latency of 5 ms or less.
- Configure the required SMB and management traffic through firewalls.

**Compute**

- Microsoft lists a minimum of 2 GB of RAM and two processor cores per server, although practical requirements will be higher depending on workload and other installed roles.

Always validate the exact requirements against the Windows Server version and topology being deployed.

### 9. Windows Server Edition Considerations

Storage Replica capabilities depend on the Windows Server edition.

- **Datacenter Edition:** Supports the full Storage Replica feature set for supported configurations.
- **Standard Edition:** Windows Server 2019 and later support a limited Storage Replica implementation. The documented limitations include one replicated volume and a maximum volume size of 2 TB.

Edition and feature limitations must be checked before designing the lab or deploying Storage Replica in an organization.

### 10. Storage Replica vs. DFS Replication

Storage Replica and DFS Replication both replicate data, but they work differently and address different requirements.

| Storage Replica | DFS Replication |
|---|---|
| Replicates at the block level | Replicates files and folders |
| Replicates volume changes | Replicates changes to files in configured replicated folders |
| Supports synchronous and asynchronous replication | Uses scheduled or continuous file replication |
| Designed for storage-level disaster recovery | Commonly used to synchronize shared folders between file servers and sites |
| Destination volume is not normally available for user writes while acting as the replication target | Replicated folders can be accessed on replication members, subject to share and NTFS permissions |
| Uses SMB 3 transport | Uses DFS Replication service and Remote Differential Compression where applicable |

Lab 68 demonstrated DFS Replication between `DC-01` and `DC-02`. That practical exercise does not demonstrate Storage Replica because the two technologies use different replication methods and configuration requirements.

### 11. Storage Replica Is Not a Backup

Storage Replica maintains a replicated copy of volume changes. It does not provide independent historical versions of files.

If a user accidentally deletes or corrupts data on the source, those changes can also be replicated to the destination. Therefore, Storage Replica must not replace a separate backup and recovery strategy.

Organizations should maintain independent backups with suitable retention, recovery testing, and protection from accidental or malicious changes.

### 12. Storage Replica and Failover Clustering

Failover Clustering manages the availability of clustered services and workloads. Storage Replica keeps storage volumes synchronized between supported servers or clusters.

The technologies can work together, but they are not interchangeable:

- Failover Clustering manages cluster membership, resource ownership, and workload failover.
- Storage Replica replicates volume data between source and destination storage.
- A cluster configuration still needs an appropriate recovery and failover plan.
- Replication alone does not automatically make every application or service highly available.

Lab 73 demonstrated a two-node Windows Server Failover Cluster. Lab 77 explains how Storage Replica can provide replicated storage for supported disaster-recovery designs.

### 13. Deployment and Validation Tools

Storage Replica can be managed through Windows PowerShell and supported management interfaces such as Windows Admin Center.

Useful PowerShell commands and tools include:

- `Install-WindowsFeature -Name Storage-Replica` — installs the Storage Replica feature.
- `Get-WindowsFeature -Name Storage-Replica` — checks feature installation.
- `Test-SRTopology` — evaluates whether the proposed topology, storage, and network are suitable and can generate a report.
- `Get-SRGroup` — displays Storage Replica groups.
- `Get-SRPartnership` — displays replication partnerships.

These commands are included as study references only. They were not executed as part of this theory lab, and no replication group or partnership was created.

## 🧭 Lab Configuration — Conceptual Deployment Plan

This lab does not include a live configuration. A practical server-to-server Storage Replica deployment would require, at minimum:

1. Two supported Windows Server systems joined to the same Active Directory forest or an appropriately trusted domain environment.
2. Separate data and log storage on each server, with matching capacities and compatible sector sizes.
3. A dedicated data volume on each server, separate from the operating system volume.
4. A dedicated log volume on each server, preferably backed by faster storage.
5. Bidirectional network connectivity with sufficient bandwidth and suitable latency for the chosen replication mode.
6. Installation of Storage Replica and its management tools.
7. Validation of the proposed topology using `Test-SRTopology`.
8. Creation of the replication groups and partnership using the supported configuration procedure.
9. Verification of replication health, source/destination roles, and replicated data.
10. A separately planned and tested failover or recovery procedure.

No additional virtual machines or disks were created for this documentation exercise. The existing NODE-1/NODE-2 failover cluster and DC-01/DC-02 domain controllers were not reconfigured for Storage Replica.

## 🔎 Verification — Knowledge Review

- Understand that Storage Replica performs block-level volume replication.
- Identify the source volume, destination volume, data volume, and log volume.
- Explain the difference between synchronous and asynchronous replication.
- Identify server-to-server, cluster-to-cluster, and stretch-cluster configurations.
- Explain why separate data and log storage are required.
- Identify the network latency and bandwidth considerations for synchronous replication.
- Explain the Windows Server Standard Edition limitations.
- Distinguish Storage Replica from DFS Replication, Failover Clustering, and backup.
- Identify `Test-SRTopology` as a tool for evaluating a proposed Storage Replica configuration.

## ⚠️ Important Notes

- This is a theory and planning lab. Storage Replica was not installed, configured, or tested.
- No Storage Replica partnership, replication group, data volume, or log volume was created.
- Lab 68 covers DFS Replication; its successful file replication test must not be presented as a Storage Replica test.
- Lab 73 covers Windows Server Failover Clustering; cluster creation alone does not configure Storage Replica.
- The destination volume is not a normal, simultaneously writable copy while it is acting as the replication destination.
- Storage Replica is not a backup solution. Independent backups are still required.
- Storage Replica requirements and edition limitations must be checked against current Microsoft documentation before a practical deployment.
- A future practical exercise would need suitable additional storage and a supported server topology. It should be planned separately rather than changing the existing cluster or domain controllers without preparation.

## 🎯 Expected Result

The learner understands the purpose and operation of Windows Server Storage Replica, its synchronous and asynchronous modes, source and destination roles, data and log volume requirements, supported deployment configurations, network considerations, and edition limitations. The learner can distinguish Storage Replica from DFS Replication, Failover Clustering, and backup, and can identify the prerequisites that must be satisfied before attempting a practical deployment.

## 🌍 Real-World Use Case

An organization may operate two data centers and need to protect important application or file-server data against a site outage. Storage Replica can maintain a synchronized copy of selected storage at a second location. Depending on network latency and recovery objectives, the organization can choose synchronous replication for zero-data-loss protection of acknowledged writes or asynchronous replication for longer-distance disaster recovery.

The organization must also design workload failover, application recovery, access permissions, monitoring, and independent backups. Storage Replica provides the storage replication component of that design, not the entire disaster-recovery solution.

## 📌 Outcome

Studied Windows Server Storage Replica and its role in high availability and disaster recovery. Reviewed block-level replication, synchronous and asynchronous modes, source and destination volumes, data and log storage requirements, SMB 3 transport, supported deployment configurations, Windows Server edition limitations, and the differences between Storage Replica and DFS Replication. Identified the infrastructure and validation steps required for a future practical deployment. No live Storage Replica configuration was performed.

## 🙏 Acknowledgment

This lab is part of my Active Directory and Windows Server homelab learning journey. Thanks for taking the time to review my documentation.

## ✍️ Author's Note

This lab documents the concepts and planning requirements for Windows Server Storage Replica. It is intentionally theory-focused because a supported practical deployment requires additional storage and a carefully prepared server topology.

The documentation does not claim that Storage Replica was installed or that data was replicated. Any future practical implementation will be documented separately with its actual configuration and verification evidence.

## ✅ Closing

Storage Replica provides Windows Server with block-level volume replication for disaster-recovery scenarios. Understanding its replication modes, supported topologies, storage layout, network requirements, and limitations is essential before deploying it. This lab completes the conceptual study of Storage Replica within the High Availability and Resilience phase without misrepresenting an unperformed practical configuration.

## 📚 Microsoft Documentation

- [Storage Replica overview](https://learn.microsoft.com/en-us/windows-server/storage/storage-replica/storage-replica-overview)
- [Server-to-server Storage Replica](https://learn.microsoft.com/en-us/windows-server/storage/storage-replica/server-to-server-storage-replication)
- [Cluster-to-cluster Storage Replica](https://learn.microsoft.com/en-us/windows-server/storage/storage-replica/cluster-to-cluster-storage-replication)
- [Test-SRTopology PowerShell reference](https://learn.microsoft.com/en-us/powershell/module/storagereplica/test-srtopology?view=windowsserver2022-ps)
