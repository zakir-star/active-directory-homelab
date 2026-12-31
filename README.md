# Active Directory Homelab

Hands-on Active Directory and Windows Server labs using **Windows Server 2022** and **VMware Workstation**.  
This repository documents my journey of building, managing, and expanding a Windows domain environment from scratch.

> **Status:** Labs 1–89 documented
> **Last updated:** December 31, 2026

---

## 🎯 Project Goals

- Build a functional Active Directory domain from the ground up
- Practice administration of domain users, Organizational Units, security groups, and domain-joined clients
- Learn Group Policy, file services, DNS, DHCP, and additional Windows Server roles
- Progress from core administration to advanced Active Directory infrastructure, storage, and recovery
- Produce clear, screenshot-supported documentation for learning and portfolio use

---

## 🧪 Lab Roadmap

The roadmap is organized into phases. Labs marked **Completed** reflect work already documented; **In Progress** identifies an active lab; **Next** and **Planned** items are future work and are not represented as completed.

### Phase 1 — Build the Domain

| Lab | Title | Status | What it covers |
|-----|-------|--------|----------------|
| **1** | [Windows Server Installation](Lab-1-Windows-Server-Installation/README.md) | ✅ Completed | Install Windows Server 2022 in VMware Workstation |
| **2** | [Active Directory Domain Services](Lab-2-Active-Directory-Domain-Services/README.md) | ✅ Completed | Install AD DS, create the domain forest, and promote the server to Domain Controller |

### Phase 2 — Manage Users and Join Clients

| Lab | Title | Status | What it covers |
|-----|-------|--------|----------------|
| **3** | [User and OU Management](Lab-3-User-and-OU-Management/README.md) | ✅ Completed | Create and organize Organizational Units and domain users |
| **4** | [Security Group Management](Lab-4-Active-Directory-Security-Group-Management/README.md) | ✅ Completed | Create a security group and manage group membership |
| **5** | [Join Windows Client to Domain](Lab-5-Join-Windows-Client-to-Domain/README.md) | ✅ Completed | Join a Windows client to `example.com` and sign in as `user01` |
| **6** | [Domain User Account Management](Lab-6-Domain-User-Acount-Management/README.md) | ✅ Completed | Disable and enable accounts, reset passwords, unlock accounts, and configure logon hours |

### Phase 3 — Manage Account Policies and Logon Rights

| Lab | Title | Status | What it covers |
|-----|-------|--------|----------------|
| **7** | [Password Policy Management Using Group Policy](Lab-7-Password-Policy-Management-Using-Group-Policy/README.md) | ✅ Completed | Configure domain password history, age, minimum length, complexity, and reversible encryption settings |
| **8** | [Account Lockout Policy Management Using Group Policy](Lab-8-Account-Lockout-Policy-Management-Using-Group-Policy/README.md) | ✅ Completed | Configure domain account lockout settings and verify lockout behavior with a test account |
| **9** | [Log on Locally](Lab-9-Login-Locally/README.md) | ✅ Completed | Demonstrate the local-account sign-in restriction and edit Default Domain Controllers Policy to allow selected domain users to log on locally to DC-01 |

### Phase 4 — File Sharing and Access Permissions

| Lab | Title | Status | What it covers |
|-----|-------|--------|----------------|
| **10** | [NTFS / Security Permissions](Lab-10-NTFS-Security-Permissions/README.md) | ✅ Completed | Configure NTFS permissions for domain accounts and verify read/write versus read-only access |
| **11** | [Share Permissions](Lab-11-Share-Permissions/README.md) | ✅ Completed | Configure share permissions on the existing `E:\IT_DATA` folder and verify access alongside NTFS permissions |
| **12** | [Map Network Drive](Lab-12-Map-Network-Drive/README.md) | ✅ Completed | Map the shared `\\DC-01\IT_DATA` folder as drive `Z:` on the Windows 10 domain client using two methods and verify the mapped drive |
| **13** | [Access-Based Enumeration (ABE)](Lab-13-Access-Based-Enumeration/README.md) | ✅ Completed | Enable ABE on the existing share and verify folder visibility and access for authorized and restricted users |
| **14** | [Hidden Shares](Lab-14-Hidden-Shares/README.md) | ✅ Completed | Create a hidden share and verify direct access using its UNC path |
| **15** | [Effective Access and Share Troubleshooting](Lab-15-Effective-Access-and-Share-Troubleshooting/README.md) | ✅ Completed | Compare effective network access before and after changing share permissions, troubleshoot access denial, and verify a successful file modification on DC-01 |
| **16** | [File Server Resource Manager (FSRM)](Lab-16-File-Server-Resource-Manager/README.md) | ✅ Completed | Configure hard and soft quotas and enforce active image-file screening |

### Phase 5 — Disk Management and Storage Fundamentals

| Lab | Title | Status | What it covers |
|-----|-------|--------|----------------|
| **17** | [Disk Partitions: Primary, Extended, and Logical](Lab-17-Disk-Partitions/) | ✅ Completed | Create and verify MBR primary, extended, and logical partitions on a separate virtual disk |
| **18** | [MBR Partition Limits and Extended Partitions](Lab-18-MBR-Partition-Limits-and-Extended-Partitions/) | ✅ Completed | Demonstrate the MBR four-entry limit, attempt a fifth primary partition, and create an extended partition containing a logical partition |
| **19** | [MBR vs. GPT Partitions](Lab-19-MBR-vs-GPT-Partitions/README.md) | ✅ Completed | Compare MBR and GPT partition styles on separate 10 GB virtual disks and verify the layouts using Disk Management and PowerShell |
| **20** | [Volume Formatting: FAT32, NTFS, and ReFS](Lab-20-Volume-Formatting-FAT32-NTFS-and-ReFS/README.md) | ✅ Completed | Create test volumes, compare FAT32, NTFS, and ReFS, and verify the file systems |
| **21** | [RAID Concepts](Lab-21-RAID-Concepts/README.md) | ✅ Completed | Understand RAID 0, RAID 1, RAID 5, RAID 6, and RAID 10, including diagrams, capacity calculations, performance, and fault tolerance |
| **22** | [Practical RAID 0 Configuration](Lab-22-Practical-RAID-Configuration/README.md) | ✅ Completed | Configure a two-disk striped volume, create a test file, and demonstrate that the volume becomes unavailable when one member disk is taken offline |
| **23** | [Practical RAID 1 Configuration](Lab-23-Practical-RAID-1-Configuration/README.md) | ✅ Completed | Configure a two-disk mirrored volume and verify continued data access while one member disk is offline |
| **24** | [Practical RAID 5 Configuration](Lab-24-Practical-RAID-5-Configuration/README.md) | ✅ Completed | Configure a three-disk parity volume and verify continued data access while one member disk is offline |
| **25** | [Practical iSCSI Configuration](Lab-25-Practical-iSCSI-Configuration/README.md) | ✅ Completed | Configure a Windows Server 2022 iSCSI target, connect a domain-joined Windows 10 initiator, and verify remote block-storage read/write access |
| **26** | [Storage Spaces](Lab-26-Storage-Spaces/README.md) | ✅ Completed | Create a storage pool from three physical disks and provision a thin two-way mirror virtual disk with an NTFS volume |

### Phase 6 — Group Policy Administration

These labs expand on the policy fundamentals introduced in Labs 7 and 8. Group Policy troubleshooting remains a future topic.

| Lab | Title | Status | What it covers |
|-----|-------|--------|----------------|
| **27** | [Deploy Wallpaper to Specific OUs or Groups](Lab-27-Deploy-Wallpaper-to-Specific-OUs-or-Groups/README.md) | ✅ Completed | Deploy a shared desktop wallpaper through a user-based GPO linked to the IT OU and verify it with domain users |
| **28** | [Remove the Computer Icon from the Desktop](Lab-28-Remove-the-Computer-Icon-from-the-Desktop/README.md) | ✅ Completed | Use a user-based GPO linked to the IT OU to disable the Computer desktop icon setting and verify it on a Windows client |
| **29** | [Configure Screen Saver Policies](Lab-29-Configure-Screen-Saver-Policies/README.md) | ✅ Completed | Deploy the Bubbles screen saver through a user-based GPO linked to the IT OU, using a restricted network share for the screen saver file |
| **30** | [Restrict Notepad](Lab-30-Restrict-Notepad/README.md) | ✅ Completed | Restrict Notepad for users in the IT OU and exclude a specific user through GPO security permissions |
| **31** | [Restrict the Run Command](Lab-31-Restrict-Run-Command/README.md) | ✅ Completed | Use a user-based GPO linked to the IT OU to remove the Run command and verify the restriction on a Windows client |
| **32** | [Restrict Command Prompt](Lab-32-Restrict-Command-Prompt/README.md) | ✅ Completed | Use a user-based GPO linked to the IT OU to block Command Prompt access and verify the restriction on a Windows client |
| **33** | [Restrict Control Panel and Settings](Lab-33-Restrict-Control-Panel-and-Settings/README.md) | ✅ Completed | Use a user-based GPO linked to the IT OU to block Control Panel and PC settings and verify the restriction on a Windows client |
| **34** | [Block Mouse Right-Click](Lab-34-Block-Mouse-Right-Click/README.md) | ✅ Completed | Use a user-based GPO linked to the IT OU to remove the default context menu and verify the restriction on the Windows desktop |
| **35** | [Folder Redirection](Lab-35-Folder-Redirection/README.md) | ✅ Completed | Configure Documents Folder Redirection through Group Policy and verify the redirected UNC location on a domain-joined client |
| **36** | [Software Deployment Using Group Policy](Lab-36-Software-Deployment-Using-Group-Policy/README.md) | ✅ Completed | Deploy an MSI-based application through Group Policy Software Installation and verify deployment on a domain-joined client |
| **37** | [Software Deployment Using Group Policy (Assigned Method)](Lab-37-Software-Deployment-Using-Group-Policy-Assigned-Method/README.md) | ✅ Completed | Assign an MSI-based application to targeted domain users and configure installation at user logon through Group Policy Software Installation |
| **38** | [Block C Drive](Lab-38-Block-C-Drive/README.md) | ✅ Completed | Use Group Policy to block access to the C: drive for targeted domain users and verify the restriction on a Windows client |

### Phase 7 — Windows User Profiles and Home Folders

| Lab | Title | Status | What it covers |
|-----|-------|--------|----------------|
| **39** | [Local User Profiles](Lab-39-Local-User-Profiles/README.md) | ✅ Completed | Compare separate Desktop environments for two domain users and verify access to a folder created directly under the C: drive |
| **40** | [Roaming User Profiles](Lab-40-Roaming-User-Profiles/README.md) | ✅ Completed | Configure a central roaming profile path for two domain users and verify their profile types and individual profile folders |
| **41** | [Home Folders](Lab-41-Home-Folders/README.md) | ✅ Completed | Configure individual Home Folders for two IT OU users, map them as drive H:, and verify user-specific folders on the Domain Controller |

### Phase 8 — Advanced Active Directory Infrastructure

| Lab | Title | Status | What it covers |
|-----|-------|--------|----------------|
| **42** | [Additional Domain Controller](Lab-42-Additional-Domain-Controller/README.md) | ✅ Completed | Install AD DS on ADC, promote it to an additional domain controller for the existing domain, and verify the domain controller and existing directory objects |
| **43** | [Active Directory Replication](Lab-43-Active-Directory-Replication/README.md) | ✅ Completed | Configure DNS settings, check replication topology from both domain controllers, initiate replication in both directions, verify replication health, and confirm an HR OU created on ADC appears on DC-01 |
| **44** | [Child Domains and Namespace Design](Lab-44-Child-Domains-and-Namespace-Design/README.md) | ✅ Completed | Deploy `guwahati.example.com` as a child domain of `example.com`, verify the parent-child trust relationship, review replication connections, and understand contiguous vs. discontiguous namespaces |
| **45** | [Read-Only Domain Controller (RODC)](Lab-45-Read-Only-Domain-Controller/README.md) | ✅ Completed | Pre-create and promote an RODC, delegate administration to a selected domain user, and verify read-only directory behavior |
| **46** | [FSMO Roles Administration and Disaster Recovery](Lab-46-FSMO-Roles-Administration-and-Disaster-Recovery/README.md) | ✅ Completed | Demonstrate FSMO role seizure to the surviving ADC after DC-01 failure, rebuild DC-01 with a fresh Windows Server 2022 installation, promote it as an additional domain controller, transfer all five FSMO roles back, and verify the final domain controller state |
| **47** | [Active Directory Trust Relationships – Theory](Lab-47-Active-Directory-Trust-Relationships-Theory/README.md) | ✅ Completed | Understand trust direction, transitivity, parent-child, tree-root, external, forest, shortcut, and realm trusts, plus authentication scopes and DNS requirements |
| **48** | [Practical Active Directory Forest Trust](Lab-48-Practical-Active-Directory-Forest-Trust/README.md) | ✅ Completed | Configure DNS Stub Zones and establish a two-way forest trust between the independent `example.com` and `corp.local` forests; verify cross-forest user authentication from an `example.com`-joined client |
| **49** | [Active Directory Sites and Subnets](Lab-49-Active-Directory-Sites-and-Subnets/README.md) | ✅ Completed | Rename the default site to `Head_Office`, create `Branch_Office-1` and `Branch_Office-2`, map the three IP subnets to their respective sites, place domain controllers in the appropriate sites, configure site links, designate DC-01 as the bridgehead server, and verify Active Directory replication |
| **50** | [Active Directory Partitions](Lab-50-Active-Directory-Partitions/README.md) | ✅ Completed | Inspect the Default, Configuration, Schema, ForestDnsZones, and DomainDnsZones naming contexts using ADSI Edit, and cross-check DNS application partition data in DNS Manager |

### Phase 9 — DNS and DHCP Services

| Lab | Title | Status | What it covers |
|-----|-------|--------|----------------|
| **51** | [DNS Fundamentals and Forward Lookup Zones](Lab-51-DNS-Fundamentals-and-Forward-Lookup-Zones/README.md) | ✅ Completed | Study DNS fundamentals, name resolution, zones, resource records, Dynamic DNS, and Active Directory-integrated DNS; create a `CLIENT-01` Host (A) record and verify FQDN resolution and connectivity from Windows 11 |
| **52** | [Reverse Lookup Zones](Lab-52-Reverse-Lookup-Zones/README.md) | ✅ Completed | Create an AD-integrated IPv4 Reverse Lookup Zone for `10.0.0.0/24`, configure a PTR record for `CLIENT-01`, and verify reverse DNS resolution from DC-01 and Windows 11 using `nslookup` and `Resolve-DnsName` |
| **53** | [Primary and Secondary DNS Zones](Lab-53-Primary-and-Secondary-DNS-Zones/README.md) | ✅ Completed | Create a Standard Primary Zone on DC-01, configure A and CNAME records, establish a read-only Secondary Zone on DC-02, restrict DNS zone transfers, configure DNS Notify, and verify transferred records |
| **54** | [Stub DNS Zones](Lab-54-Stub-DNS-Zone/README.md) | ✅ Completed | Create an Active Directory-integrated Stub Zone on DC-02, configure DC-01 as the Master DNS Server, transfer the required SOA, NS, and name-server address records, and verify DNS resolution from DC-02 |
| **55** | [DHCP Server Installation and Configuration](Lab-55-DHCP-Server-Installation-and-Configuration/README.md) | ✅ Completed | Install and configure Windows DHCP, create and activate an IPv4 scope with exclusions and DHCP options, verify DORA and dynamic leases in Wireshark, configure a client reservation, and enable MAC address Allow filtering |
| **56** | [DHCP Failover Configuration (Load Balance Mode)](Lab-56-DHCP-Failover-Configuration/README.md) | ✅ Completed | Configure DHCP Failover between DC-01 and DC-02 using Load Balance Mode with a 65:35 distribution, verify scope replication, and test DHCP service continuity from DC-02 after stopping the DHCP Server service on DC-01 |

### Phase 10 — Web, Deployment, and Remote Access

| Lab | Title | Status | What it covers |
|-----|-------|--------|----------------|
| **57** | [IIS – Installation and Website Configuration](Lab-57-IIS-Installation-and-Website-Configuration/README.md) | ✅ Completed | Install IIS with selected additional role services, configure DNS records for `infozak.com`, host and verify the Infozak website, create and verify a `sales` virtual directory, and change the HTTP binding from port 80 to 8080 |
| **58** | [IIS – Advanced Configuration and HTTPS](Lab-58-IIS-Advanced-Configuration-and-HTTPS/README.md) | ✅ Completed | Create the `travel.com` DNS zone and IIS website, configure HTTP redirection from `infozak.com`, create a self-signed certificate, configure HTTPS with SNI, and verify IP-based website access from CLIENT-01 |
| **59** | [Windows Admin Center (WAC)](Lab-59-Windows-Admin-Center/README.md) | ✅ Completed | Install and access WAC from CLIENT-01, connect to DC-01 using its FQDN, explore server-management sections, create a remote folder, and remove and verify removal of the DHCP Server role; document additional WAC tools in theory |
| **60** | [Routing and Remote Access Service (RRAS) – LAN Routing](Lab-60-Routing-and-Remote-Access-Service/README.md) | ✅ Completed | Configure RRAS LAN Routing on a dual-homed Windows Server to connect the `10.0.0.0/24` and `192.168.1.0/24` subnets, verify bidirectional connectivity, and promote `DC-02` as an additional domain controller |
| **61** | [Windows Deployment Services (WDS)](Lab-61-Windows-Deployment-Services/README.md) | ✅ Completed | Configure WDS with Active Directory integration, add the Windows PE boot image and Windows 10 Pro install image, start the WDS server, and verify PXE boot and initiation of a Windows 10 Pro deployment |
| **62** | [Remote Desktop Services (RDS)](Lab-62-Remote-Desktop-Services/README.md) | ✅ Completed | Deploy Quick Start session-based RDS on DC-02, configure DC-01 as the RD Licensing server with Per User mode, verify concurrent remote sessions for two domain users, configure HTTPS for RD Web Access, and launch Calculator through RemoteApp |
| **63** | [VPN Server Configuration](Lab-63-VPN-Server-Configuration/README.md) | ✅ Completed | Configure RRAS VPN access on DC-02, allow an Active Directory user to authenticate, test an initial PPTP connection, configure a self-signed certificate for SSTP, assign VPN client addresses from a static pool, and verify access to DC-01.example.com |

### Phase 11 — Backup and Disaster Recovery

| Lab | Title | Status | What it covers |
|-----|-------|--------|----------------|
| **64** | [File and Folder Backup](Lab-64-File-and-Folder-Backup/README.md) | ✅ Completed | Install Windows Server Backup, back up and recover selected files and folders using local and remote destinations, and configure a daily backup schedule |
| **65** | [System State Backup and Recovery](Lab-65-System-State-Backup/README.md) | ✅ Completed | Create a System State backup of DC-02, recover it in Directory Services Restore Mode (DSRM), and verify restoration of a deleted domain user |
| **66** | [Bare-Metal Backup and Recovery](Lab-66-Bare-Metal-Backup-and-Recovery/README.md) | ✅ Completed | Create a Bare-Metal Recovery backup of DC-02, replace its original OS disk, restore the system image onto a new virtual disk, and verify successful startup and access to Active Directory Users and Computers |

### Phase 12 — Advanced File Services and Caching

These labs cover distributed file access, replication, caching, and storage efficiency, extending the file-server fundamentals introduced in Phase 4.

| Lab | Title | Status | What it covers |
|-----|-------|--------|----------------|
| **67** | [DFS Namespaces](Lab-67-Distributed-File-System-DFS-Namespace/README.md) | ✅ Completed | Create the domain-based `\\example.com\IT_Cources` namespace, add MCSA and CCNA folder targets hosted on DC-01 and DC-02, and verify access through the namespace from CLIENT-01 using mapped drive `Z:` |
| **68** | [DFS Replication](Lab-68-DFS-Replication/README.md) | ✅ Completed | Configure a Multipurpose Replication Group named `Replication-1` between DC-01 and DC-02 using Full Mesh topology, continuous replication, and Full bandwidth; verify a client-created file is replicated to both members |
| **69** | [Data Deduplication](Lab-69-Data-Deduplication/README.md) | ✅ Completed | Install the Data Deduplication role service, configure the `E:\` volume for General purpose file server optimization, run and monitor an optimization job, and verify a 54% deduplication rate with 5.26 GB in reported savings |
| **70** | [Network File System (NFS)](Lab-70-Network-File-System-NFS/README.md) | ✅ Completed | Configure a Windows Server NFS share, mount it from a Red Hat Linux client, and verify bidirectional file access |

### Phase 13 — Hyper-V and Virtualization

Hyper-V labs will be performed only where the host hardware and nested-virtualization setup support them. VMware Workstation remains the current lab hypervisor.

| Lab | Title | Status | What it covers |
|-----|-------|--------|----------------|
| **71** | [Hyper-V Installation and Virtual Machine Configuration](Lab-71-Hyper-V-Installation-and-Virtual-Machine-Configuration/README.md) | ✅ Completed | Enable nested virtualization, install Hyper-V on DC-01, create an External virtual switch named SW-1, and deploy and install Windows Server on the Generation 2 DC-02 virtual machine |
| **72** | [Hyper-V Virtual Disk, Checkpoint, and VM Export Management](Lab-72-Hyper-V-Virtual-Disk-Checkpoint-and-VM-Export/README.md) | ✅ Completed | Create and attach a 5 GB fixed-size VHD, initialize and format it as an NTFS volume, create and apply VM checkpoints, promote DC-02 as the root domain controller for lab.local, and export the virtual machine; review import concepts in theory |

### Phase 14 — High Availability and Resilience

Some exercises require multiple Windows Server VMs, compatible storage, and additional host resources; practical implementation will depend on lab support.

| Lab | Title | Status | What it covers |
|-----|-------|--------|----------------|
| **73** | [Windows Server Failover Clustering](Lab-73-Windows-Server-Failover-Clustering/README.md) | ✅ Completed | Configure a two-node cluster using NODE-1 and NODE-2, validate the configuration, create the Cluster-1 access point, connect shared iSCSI storage, and perform a node shutdown test |
| **74** | [Cluster Quorum and Disk Witness](Lab-74-Cluster-Quorum-and-Witness/README.md) | ✅ Completed | Create a 1 GB iSCSI disk on DC-01, connect it to NODE-1 and NODE-2, add it to Cluster-1 as a disk witness, and verify cluster status and shared-folder access during a node shutdown test |
| **75** | [Network Load Balancing (NLB)](Lab-75-Network-Load-Balancing/README.md) | ✅ Completed | Configure a two-host multicast NLB cluster, publish the cluster IP through DNS, and verify IIS host failover when NLB-01 is shut down |
| **76** | [NIC Teaming Configuration and Load Balancing](Lab-76-NIC-Teaming-Configuration/README.md) | ✅ Completed | Create a separate three-adapter NIC team on NLB-01 and NLB-02 using Switch Independent mode and Address Hash load balancing, assign team interface IP addresses, and verify connectivity continuity after disabling two adapters on NLB-01 |
| **77** | [Storage Replica Configuration and Replication Verification](Lab-77-Storage-Replica-and-Replicated-Storage/README.md) | ✅ Completed | Configure server-to-server Storage Replica between NLB-01 and NLB-02, validate the topology, monitor block-level replication, and switch the primary source |

### Phase 15 — Advanced Identity and Certificate Services

| Lab | Title | Status | What it covers |
|-----|-------|--------|----------------|
| **78** | [AD CS — CA Installation and Computer Certificate Enrollment](Lab-78-AD-CS-Computer-Certificate-Enrollment/README.md) | ✅ Completed | Configure DC-01 as an Enterprise Root CA, configure AD CS enrollment web services, deploy computer auto-enrollment through Group Policy, and verify the issued certificate on CLIENT-01 and DC-01 |
| **79** | [AD CS — User Certificate Enrollment](Lab-79-AD-CS-User-Certificate-Enrollment/README.md) | ✅ Completed | Duplicate and publish a custom user certificate template, grant enrollment permissions to IT_Users-Group, enable user auto-enrollment through a GPO linked to the IT OU, and verify the certificate on CLIENT-01 and DC-01 |
| **80** | [IIS HTTPS Configuration Using a Self-Signed Certificate and Group Policy](Lab-80-IIS-HTTPS-Self-Signed-Certificate-and-Group-Policy/README.md) | ✅ Completed | Create a self-signed certificate in IIS, configure the Default Web Site HTTPS binding on port 443, deploy the public certificate to domain computers through a domain-linked GPO, and verify trusted HTTPS access from CLIENT-01 |
| **81** | [Kerberos Policy Configuration and Verification](Lab-81-Kerberos-Policy-Configuration/README.md) | ✅ Completed | Review the Default Domain Policy Kerberos settings, configure service and user ticket lifetimes to 8 hours, retain the other policy defaults, refresh Group Policy, and inspect ticket information with klist |
| **82** | [Active Directory Federation Services (AD FS)](Lab-82-Active-Directory-Federation-Services/README.md) | ✅ Completed | Publish a custom AD FS certificate template, enroll a SAN-enabled certificate, configure the first federation server with a gMSA and Windows Internal Database, create the federation DNS alias, enable IdP-Initiated Sign-On, and verify domain-user authentication |
| **83** | [Active Directory Lightweight Directory Services (AD LDS)](Lab-83-Active-Directory-Lightweight-Directory-Services/README.md) | ✅ Completed | Install a primary AD LDS instance, create an application directory partition and user object, configure directory attributes, deploy a replica instance on a second member server, and verify the object through ADSI Edit |
| **84** | [Active Directory Rights Management Services (AD RMS)](Lab-84-Active-Directory-Rights-Management-Services/README.md) | ✅ Completed | Deploy an AD RMS root cluster on DC-01 using Windows Internal Database, an IIS domain certificate, HTTPS, centrally managed key storage, and SCP registration; document the planned Office document-rights demonstration separately because client-side testing remains pending |
| **85** | [Active Directory Auditing](Lab-85-Active-Directory-Auditing/README.md) | ✅ Completed | Configure selected Advanced Audit Policies and verify security events for account logon, account lockout, user-account management, file-share access, and security-group membership changes |

### Phase 16 — Server Operations and Maintenance

| Lab | Title | Status | What it covers |
|-----|-------|--------|----------------|
| **86** | [Windows Server Update Services (WSUS)](Lab-86-Windows-Server-Update-Services/README.md) | ✅ Completed | Install WSUS on DC-01, synchronize selected Windows 10 updates, configure a domain-linked WSUS GPO, approve updates for a computer group, and verify CLIENT-01 and CLIENT-02 without direct internet connectivity |
| **87** | [Server Core and Remote Administration](Lab-87-Server-Core-and-Remote-Administration/README.md) | ✅ Completed | Install Windows Server 2022 Server Core, join it to the domain, install DHCP remotely, and create and activate an IPv4 scope from DC-01 |
| **88** | [PowerShell for Windows Server Administration](Lab-88-PowerShell-for-Windows-Server-Administration/README.md) | ✅ Completed | Use PowerShell ISE to configure Windows Server 2022, deploy the `example.com` forest and Domain Controller, verify AD DS and DNS, and manage OUs, domain users, and security-group membership |
| **89** | [Event Viewer and Performance Monitoring](Lab-89-Event-Viewer-and-Performance-Monitoring/README.md) | ✅ Completed | Inspect and filter Windows event logs, create a Custom View, export an EVTX log, configure Windows Event Forwarding from CLIENT-01 to DC-01, and use Task Manager, Resource Monitor, Performance Monitor, and a User Defined Data Collector Set to review system activity |
| **90** | [Server Role Maintenance, Migration, and Troubleshooting](Lab-90/README.md) | 🚧 In Progress | Review server health, update and disk status, resource utilization, migration planning, and structured troubleshooting |

### Phase 17 — Additional Windows Server Infrastructure Services

These topics focus on Windows Server roles and infrastructure features rather than general networking labs.

| Lab | Title | Status | What it covers |
|-----|-------|--------|----------------|
| **91** | IP Address Management (IPAM) | 📋 Planned | Explore centralized management and monitoring of supported DHCP and DNS infrastructure |
| **92** | Network Policy Server (NPS) and RADIUS | 📋 Planned | Understand network policy, RADIUS authentication, and supported test scenarios |
| **93** | DirectAccess and Remote Connectivity Concepts | 📋 Planned | Learn DirectAccess purpose, prerequisites, and how it differs from the remote-access VPN lab; focus on architecture and comparison rather than repeating VPN configuration |
| **94** | IPv6 Configuration on Windows Server | 📋 Planned | Configure and verify IPv6 settings in an isolated Windows Server lab |
| **95** | DNSSEC | 📋 Planned | Explore DNSSEC signing, validation, and prerequisites |
| **96** | DHCP Troubleshooting, Backup, and Migration | 📋 Planned | Investigate lease and scope issues and practice supported backup/restore or migration workflows |
---

## 🛠️ Quick AD Administration Tasks

Short, focused guides for common Active Directory tasks that complement the main lab sequence. These remain separate from the numbered labs and will be documented as each task is completed.

| Task | Topic | Status | What it covers |
|------|-------|--------|----------------|
| **1** | Delete an OU Protected from Accidental Deletion | 🔜 Next | Enable Advanced Features in ADUC, remove the protection setting, and safely delete a test OU |
| **2** | Check How Many Group Policies Are Applied to a User | 📋 Planned | Use `gpresult` to identify and review the Group Policy Objects applied to a domain user |
| **3** | Delegate Control of an OU | 📋 Planned | Delegate specific tasks without granting full Domain Admin privileges |
| **7** | Enable Active Directory Recycle Bin | 📋 Planned | Use Active Directory Administrative Center (ADAC) to enable recovery of accidentally deleted users, groups, and OUs; only objects deleted after enablement are recoverable |

> **Note:** Quick AD Administration Tasks are short reference guides, separate from the numbered lab sequence.


## 🚀 How to Follow Along

1. Start with Lab 1 and follow the numbered labs in order.
2. Open each lab folder's `README.md` for steps, configuration details, and selected screenshots.
3. Use **Quick AD Administration Tasks** for short guides to common administrative actions.
4. Practice in an isolated lab environment and capture your own evidence.
5. Items marked **Next** or **Planned** are roadmap items, not completed work.


## 🧠 Skills Demonstrated

- Windows Server 2022 installation and initial configuration
- Active Directory Domain Services installation, forest creation, promotion of an additional domain controller, and replication verification between domain controllers
- Organizational Unit, domain user, and security group administration
- Domain joining and domain authentication from a Windows client
- Domain user account administration, including password resets and account unlocks
- Group Policy password policy configuration and verification
- Account lockout policy configuration and testing
- User-based Group Policy restrictions for applications and Windows interface features, including Notepad, the Run command, Command Prompt, Control Panel, PC settings, and mouse right-click
- Individual GPO security-permission exclusions
- User Rights Assignment through Default Domain Controllers Policy, including local logon rights
- Group Policy Software Installation using Published and Assigned deployment methods
- MBR and GPT partition styles, disk partition limits, and volume formatting verification
- RAID 0 striping, RAID 1 mirroring, and RAID 5 parity configuration, including single-member offline availability tests
- iSCSI target creation, initiator IQN authorization, remote disk initialization, NTFS formatting, and client read/write verification
- Storage Spaces pool creation, thin-provisioned virtual disk configuration, two-way mirroring, and volume allocation verification
- Mapping shared folders as network drives using File Explorer
- Configuring Access-Based Enumeration and verifying folder visibility against permissions
- Troubleshooting effective network access by comparing NTFS and share permissions, then verifying successful shared-file modification
- File Server Resource Manager (FSRM) quota management using hard and soft quotas
- Active file screening to block image files using predefined FSRM templates
- Local and roaming user profile configuration and verification for domain users
- Active Directory replication topology checks, partner connection review, and replication health verification using repadmin
- Active Directory Sites and Services administration, including site creation, subnet mapping, domain controller placement, site links, bridgehead server configuration, and replication verification
- Active Directory naming contexts and directory partitions, including the domain, configuration, schema, and DNS application partitions, inspected using ADSI Edit
- DNS fundamentals, forward and reverse lookup zones, standard Primary and Secondary DNS zones, Active Directory-integrated Stub Zones, Host (A), CNAME, and PTR record handling, DNS zone transfers, FQDN and reverse DNS resolution with `nslookup` and `Resolve-DnsName`, and hostname connectivity testing
- Windows Server DHCP scope creation and activation, exclusions, lease duration and DHCP options, DORA packet inspection with Wireshark, DHCP reservations, and MAC address Allow filtering
- Windows Server RRAS installation and LAN Routing configuration between two IPv4 subnets, with bidirectional ping verification
- Windows Deployment Services (WDS) configuration with Active Directory integration, Windows PE boot image and Windows 10 Pro install image import, WDS service startup, and PXE-based deployment testing
- Remote Desktop Services Quick Start session-based deployment, RD Connection Broker, RD Web Access, RD Session Host, RD Licensing server configuration with Per User mode, concurrent remote sessions, HTTPS certificate binding, and RemoteApp delivery
- Remote-access VPN configuration using Windows Server RRAS, Active Directory dial-in permissions, PPTP and SSTP connection testing, self-signed certificate creation and client trust configuration, SSL certificate binding, static VPN address pools, and VPN client connectivity verification
- Windows Admin Center installation and remote server management from a domain-joined client, including server overview, services, processes, storage, networks, Remote Desktop, files and sharing, roles and features, remote folder creation, and server-role removal
- FSMO role identification, seizure, transfer, and verification during a domain controller disaster-recovery scenario
- DFS Namespace installation and domain-based namespace configuration, folder targets across multiple servers, and client access through a consistent namespace path
- DFS Replication role installation, Multipurpose Replication Group configuration, Full Mesh topology, continuous replication settings, Primary Member selection, replicated folder configuration, and client-initiated file replication verification across two domain controllers
- Windows Server Data Deduplication role installation, General purpose file server configuration, optimization job execution and monitoring with PowerShell, and verification of deduplication rate, reported storage savings, and volume free space
- Windows Server NFS share creation, client host permissions, Red Hat Linux NFS mounting, and bidirectional cross-platform file access verification
- Nested virtualization setup in VMware Workstation, Hyper-V role installation, External virtual switch configuration, Generation 2 virtual machine creation, virtual hard disk placement, and Windows Server installation
- Hyper-V fixed-size virtual hard disk creation and attachment, guest disk initialization and NTFS volume formatting, checkpoint creation and restoration, separate test-forest domain controller deployment, and virtual machine export
- Windows Server Failover Clustering feature installation, configuration validation, two-node cluster creation, cluster access-point configuration, shared iSCSI storage, and basic node shutdown testing
- Network Load Balancing feature installation, multicast cluster configuration, HTTP and HTTPS port rules, DNS cluster-name resolution, IIS host identification, and host failover verification
- Windows Server NIC Teaming configuration using Switch Independent mode, Address Hash load balancing, multiple active adapters, team interface IP configuration, and adapter redundancy testing
- Windows Server Storage Replica installation on two hosts, matching GPT data and log volume preparation, topology validation with Test-SRTopology, server-to-server replication partnership creation, replication monitoring with Performance Monitor, and primary-source switching with replicated-data verification
- Active Directory Certificate Services installation and Enterprise Root CA configuration, CES and CEP setup, Group Policy computer certificate auto-enrollment, custom user certificate template creation and publication, security-group-based Read/Enroll/Autoenroll permissions, user certificate auto-enrollment through a GPO linked to the IT OU, and certificate issuance verification on a domain-joined client
- Kerberos authentication fundamentals, domain Kerberos policy configuration, service ticket and user ticket lifetime management, Group Policy refresh, and ticket-cache inspection using klist
- Active Directory Federation Services deployment, custom Web Server certificate template publication, SAN-enabled federation SSL certificate enrollment, KDS root key creation, Group Managed Service Account configuration, Windows Internal Database selection, federation DNS alias configuration, AD FS endpoint inspection, IdP-Initiated Sign-On enablement, and domain-user sign-in verification
- Active Directory Rights Management Services deployment, Enterprise Root CA and IIS domain certificate preparation, AD RMS root cluster configuration with Windows Internal Database and centrally managed key storage, HTTPS cluster address and SCP registration, and distinction between file-share permissions and document usage rights; Office client-side rights testing remains pending
- Active Directory auditing through Advanced Audit Policy Configuration, including account-logon and account-lockout auditing, user-account management, file-share access auditing, security-group membership changes, and Security event review in Event Viewer
- Windows Server Update Services (WSUS) installation, post-installation configuration, Microsoft Update synchronization, product and classification selection, update approval, WSUS computer groups, domain-linked Windows Update Group Policy, and client detection/reporting verification
- Windows Server Core installation and initial configuration with SConfig, static IPv4 and DNS configuration, domain joining, remote management, Server Manager remote-server administration, DHCP Server role installation, DHCP authorization, remote DHCP console administration, and IPv4 scope creation and activation
- PowerShell fundamentals and Windows Server administration using PowerShell ISE, including Verb-Noun naming, command discovery and help, command types, variables, modules, pipeline operations, server configuration, AD DS deployment, and Active Directory OU, user, and security-group management
- Windows event-log administration using Event Viewer, event filtering and Custom Views, EVTX export, Windows Event Forwarding from a domain-joined client, and system performance inspection with Task Manager, Resource Monitor, Performance Monitor, and User Defined Data Collector Sets

---

## 👤 Author

**Zakir Hussain**

## 📬 Contact

[![GitHub](https://img.shields.io/badge/GitHub-zakir--star-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/zakir-star)  

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Zakir%20Hussain-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/zakir-hussain-18b998196)

[![Email](https://img.shields.io/badge/Email-zh24074@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:zh24074@gmail.com)

---

## 📌 Notes

- This is a **learning and portfolio project**.
- Configuration is performed in an isolated lab environment, not in production.
- Passwords shown in screenshots are lab-only and should not be reused.
- Feedback and suggestions are welcome. Please open an issue.
