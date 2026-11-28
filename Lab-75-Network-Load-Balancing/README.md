# Lab 75: Network Load Balancing (NLB)

## 🎯 Objective

Install Network Load Balancing (NLB) on two Windows Server 2022 hosts, create a multicast NLB cluster with a shared virtual IP address, configure HTTP and HTTPS port rules, publish the cluster address through DNS, and verify that IIS content remains accessible through the cluster name when one host is shut down.

## 🖥️ Lab Environment

- 🖥️ **Hypervisor:** VMware Workstation
- 🏢 **Operating System:** Windows Server 2022
- 🌐 **Active Directory Domain:** `example.com`
- 🏢 **Domain Controller and DNS Server:** `DC-01`
- 🔢 **DC-01 IP Address:** `10.0.0.1/24`
- ⚖️ **NLB Host 1:** `NLB-01`
- 🔢 **NLB-01 IP Address:** `10.0.0.2/24`
- ⚖️ **NLB Host 2:** `NLB-02`
- 🔢 **NLB-02 IP Address:** `10.0.0.3/24`
- 🌐 **NLB Cluster IP Address:** `10.0.0.100`
- 🏷️ **DNS Host (A) Record:** `nlb.example.com`
- 🔀 **Cluster Operation Mode:** Multicast
- 🔢 **Host Priority:** NLB-01 — `1`; NLB-02 — `2`
- 🌐 **Port Rules:** HTTP — `80`; HTTPS — `443`
- ⚖️ **Filtering Mode:** Multiple host
- 🔗 **Affinity:** None
- 🖥️ **Web Server Role:** IIS (preinstalled on both NLB hosts)
- 🛠️ **Tools:** Server Manager, Network Load Balancing Manager, DNS Manager, IIS, and Microsoft Edge

## 📚 Theory — Network Load Balancing (NLB)

### What Is Network Load Balancing?

Network Load Balancing (NLB) is a Windows Server feature that distributes incoming TCP/IP network traffic across multiple servers in an NLB cluster. It is commonly used to improve the availability and scalability of stateless network applications, such as websites and web services.

An NLB cluster presents a shared cluster IP address to clients. Instead of connecting directly to an individual server, clients connect to the cluster address. NLB distributes eligible incoming traffic among the cluster hosts according to the configured port rules and host availability.

In this lab, NLB-01 and NLB-02 host IIS websites and share the cluster IP address `10.0.0.100`. The DNS name `nlb.example.com` resolves to that address.

### How NLB Works

Each server participating in an NLB cluster is called a **host**. The hosts share a virtual cluster address and process incoming network traffic according to the cluster's port rules.

NLB monitors the participating hosts and converges cluster membership when a host joins or leaves. When one host becomes unavailable, the remaining available host can continue handling eligible client requests.

NLB does not replicate website files or application data between hosts. Administrators must keep the application content and configuration consistent across all cluster members using an appropriate deployment or replication method.

### NLB Cluster Components

- **Cluster IP address:** The shared virtual IP address clients use to reach the NLB cluster.
- **Cluster host:** A Windows Server participating in the NLB cluster and processing eligible network traffic.
- **Host priority:** A unique priority value assigned to each host. It identifies the host and is used by NLB when determining host-specific handling.
- **Port rules:** Define which incoming traffic is handled by the cluster, including port ranges, protocols, and filtering behavior.
- **Affinity:** Controls whether requests from a client are directed consistently to the same cluster host. The available affinity options depend on the application and traffic requirements.
- **Convergence:** The process through which NLB updates cluster membership and traffic handling after a host joins, leaves, or becomes unavailable.

### NLB Operation Modes

NLB supports two cluster operation modes:

- **Unicast:** NLB changes the MAC address of the cluster network adapter to a shared cluster MAC address. This mode can require additional network adapter or switch configuration for communication between cluster hosts.
- **Multicast:** NLB assigns a multicast MAC address to the cluster. The hosts retain their individual MAC addresses, which can make communication between cluster hosts more straightforward. Network switches may require appropriate multicast or IGMP configuration depending on the network design.

This lab uses **Multicast** mode.

### Port Rules and Filtering Modes

Port rules determine which incoming traffic NLB handles and how that traffic is distributed.

The filtering modes include:

- **Multiple host:** Multiple cluster hosts can handle traffic covered by the rule. NLB distributes incoming requests among the available hosts.
- **Single host:** Only one selected host handles traffic covered by the rule.
- **Disable this port range:** Traffic matching the configured port range is not handled by the cluster.

A port rule also specifies the protocol, port range, and affinity setting. In this lab, rules were created for ports `80` and `443`, with **Both** selected for the protocol and **None** selected for affinity.

HTTP normally uses TCP port 80, and HTTPS normally uses TCP port 443. The **Both** protocol selection is recorded here because that is what was selected in this lab's NLB port-rule wizard.

### Client Affinity

Affinity determines whether requests from a client are directed to the same NLB host.

- **None:** No client affinity is maintained. Requests can be handled by different available hosts.
- **Single:** Requests from a client IP address are directed to the same host.
- **Network:** Requests from clients in the same Class C network are directed to the same host.

The lab uses **None** for both configured port rules. This is suitable for a simple demonstration using identical static IIS pages. Applications that maintain session state locally may require a different affinity strategy or shared session-state design.

### NLB and IIS

Internet Information Services (IIS) is Microsoft's web server platform for hosting websites and web applications on Windows Server.

NLB and IIS perform different roles:

- **IIS** hosts and serves the website content on each server.
- **NLB** distributes eligible incoming client traffic across the cluster hosts.

NLB does not install IIS or copy website files between hosts. Each host must have the required web server role, website content, and application configuration. In this lab, IIS was already installed on both NLB-01 and NLB-02. The default IIS page on each host was customized with a different heading so that the responding host could be identified during testing.

### NLB High Availability and Load Distribution

NLB can improve the availability of supported network services by allowing multiple hosts to participate in serving client requests. When a host becomes unavailable, NLB updates cluster membership so that the remaining available hosts can handle eligible traffic.

NLB is not the same as Windows Server Failover Clustering (WSFC):

| Network Load Balancing (NLB) | Windows Server Failover Clustering (WSFC) |
|---|---|
| Distributes incoming network traffic across multiple hosts | Provides failover for clustered roles and workloads |
| Commonly used for stateless services such as web applications | Commonly used for workloads designed to run as clustered roles |
| Hosts generally run their own application instances | Cluster resources and roles are managed by the cluster |
| Does not replicate application content or data | Can coordinate access to supported clustered storage and resources |

The appropriate technology depends on the application, storage design, and availability requirements.

### 🌍 Where NLB Is Used

Organizations can use NLB to distribute client requests across multiple web servers hosting the same website or web application. For example, a company may deploy two or more IIS servers behind a shared cluster address so that users continue to reach the service if one host becomes unavailable. Administrators must also plan for consistent website content, application state, DNS, network switch behavior, monitoring, and secure HTTPS configuration.

## ⚙️ Lab Configuration

### Step 1 — Install Network Load Balancing on Both Hosts

1. Sign in to `NLB-01`.
2. Open **Server Manager → Manage → Add Roles and Features**.
3. Continue through the wizard until the **Features** page.
4. Select **Network Load Balancing**.
5. Complete the wizard and wait for the feature installation to finish.
6. Repeat the same process on `NLB-02`.
7. Confirm that Network Load Balancing is installed on both servers.

IIS was already installed on both NLB hosts before this lab configuration.

**📸 Screenshot 1 — Network Load Balancing feature installed on NLB-01 and NLB-02**

![NLB feature installed on NLB-01 and NLB-02](screenshots/Screenshot%20(1).png)

### Step 2 — Create the NLB Cluster on NLB-01

1. Sign in to `NLB-01`.
2. Open **Server Manager → Tools → Network Load Balancing Manager**.
3. In Network Load Balancing Manager, right-click **Network Load Balancing Clusters** and select **New Cluster**.
4. On **New Cluster: Connect**, enter the host IP address:

   ```text
   10.0.0.2
   ```

5. Click **Connect**.
6. Select the network interface **Ethernet0**, which has IP address `10.0.0.2`, and click **Next**.
7. On **Host Parameters**, set the priority to `1` and click **Next**.
8. On **Cluster IP Addresses**, click **Add**.
9. Enter the cluster IP address and subnet mask:

   | Setting | Value |
   |---|---|
   | IP address | `10.0.0.100` |
   | Subnet mask | `255.255.255.0 (/24)` |

10. Click **OK**, then click **Next**.
11. On **Cluster Parameters**, select **Multicast** as the cluster operation mode.
12. Click **Next**.
13. On **Port Rules**, click **Add** to create the HTTP rule.
14. Configure the first port rule:

   | Setting | Value |
   |---|---|
   | Port range | `80` to `80` |
   | Protocols | Both |
   | Filtering mode | Multiple host |
   | Affinity | None |

15. Click **OK**.
16. Click **Add** again to create the HTTPS rule.
17. Configure the second port rule:

   | Setting | Value |
   |---|---|
   | Port range | `443` to `443` |
   | Protocols | Both |
   | Filtering mode | Multiple host |
   | Affinity | None |

18. Click **OK**, review the configured port rules, and click **Finish**.
19. Wait for the cluster to be created and confirm that the cluster address is `10.0.0.100` and NLB-01 is listed as its first host.

**📸 Screenshot 2 — New NLB cluster configured with the 10.0.0.100 cluster IP**

![New NLB cluster configured with the 10.0.0.100 cluster IP](screenshots/Screenshot%20(2).png)

**📸 Screenshot 3 — HTTP and HTTPS port rules configured on the NLB cluster**

![HTTP and HTTPS port rules configured on the NLB cluster](screenshots/Screenshot%20(3).png)

### Step 3 — Add NLB-02 to the Existing Cluster

1. In Network Load Balancing Manager on `NLB-01`, right-click the cluster and select **Add Host to Cluster**.
2. On the connection page, enter the IP address of `NLB-02`:

   ```text
   10.0.0.3
   ```

3. Click **Connect**.
4. Select the network interface with IP address `10.0.0.3` and click **Next**.
5. On **Host Parameters**, set the priority to `2` and click **Next**.
6. Review the existing port rules. Confirm that the HTTP and HTTPS rules are present.
7. Click **Finish**.
8. Wait for NLB-02 to be added and for the cluster to converge.
9. Confirm that both NLB-01 and NLB-02 appear as hosts in the cluster.

**📸 Screenshot 4 — NLB-01 and NLB-02 successfully added to the NLB cluster**

![NLB-01 and NLB-02 successfully added to the NLB cluster](screenshots/Screenshot%20(4).png)

### Step 4 — Customize the IIS Default Page on NLB-01

1. Sign in to `NLB-01`.
2. Open File Explorer and navigate to:

   ```text
   C:\inetpub\wwwroot
   ```

3. Right-click the default HTML file and select **Open with → Notepad**.
4. Add the following heading above the existing `<title>` tag:

   ```html
   <h1>NLB-01</h1>
   ```

5. Save the HTML file.
6. Keep the existing IIS page content unchanged apart from the added heading.

**📸 Screenshot 5 — NLB-01 IIS default page customized with the NLB-01 heading**

![NLB-01 IIS default page customized with the NLB-01 heading](screenshots/Screenshot%20(5).png)

### Step 5 — Customize the IIS Default Page on NLB-02

1. Sign in to `NLB-02`.
2. Open File Explorer and navigate to:

   ```text
   C:\inetpub\wwwroot
   ```

3. Right-click the default HTML file and select **Open with → Notepad**.
4. Add the following heading above the existing `<title>` tag:

   ```html
   <h1>NLB-02</h1>
   ```

5. Save the HTML file.
6. Keep the existing IIS page content unchanged apart from the added heading.

**📸 Screenshot 6 — NLB-02 IIS default page customized with the NLB-02 heading**

![NLB-02 IIS default page customized with the NLB-02 heading](screenshots/Screenshot%20(6).png)

### Step 6 — Create the DNS Host (A) Record on DC-01

1. Sign in to `DC-01`.
2. Open **Server Manager → Tools → DNS**.
3. Expand the DNS server, expand **Forward Lookup Zones**, and select `example.com`.
4. Right-click the `example.com` zone and select **New Host (A or AAAA)**.
5. Enter the following details:

   | Setting | Value |
   |---|---|
   | Name | `nlb` |
   | IP address | `10.0.0.100` |

6. Click **Add Host** and confirm that the record was created.
7. Verify that the `nlb` Host (A) record appears in the `example.com` zone.

The resulting fully qualified domain name is:

```text
nlb.example.com
```

**📸 Screenshot 7 — DNS Host (A) record nlb pointing to 10.0.0.100**

![DNS Host (A) record nlb pointing to 10.0.0.100](screenshots/Screenshot%20(7).png)

### Step 7 — Verify Website Access Through the NLB Cluster

1. On `DC-01`, open Microsoft Edge.
2. Enter the cluster DNS name:

   ```text
   http://nlb.example.com
   ```

3. Wait for the IIS default page to load.
4. Confirm that the heading displayed on the page is:

   ```text
   NLB-01
   ```

5. Record the host response displayed during this initial test.

**📸 Screenshot 8 — nlb.example.com displaying the IIS page from NLB-01**

![nlb.example.com displaying the IIS page from NLB-01](screenshots/Screenshot%20(8).png)

### Step 8 — Verify NLB Host Failover by Shutting Down NLB-01

1. Shut down `NLB-01`.
2. Return to `DC-01` and open or refresh Microsoft Edge.
3. Browse to the same cluster DNS name:

   ```text
   http://nlb.example.com
   ```

4. Wait for the page to load.
5. Confirm that the IIS page now displays the heading:

   ```text
   NLB-02
   ```

6. This confirms that the website remained accessible through the cluster address while NLB-01 was shut down, and that NLB-02 handled the tested request.

**📸 Screenshot 9 — nlb.example.com displaying the IIS page from NLB-02 while NLB-01 is shut down**

![nlb.example.com displaying the IIS page from NLB-02 while NLB-01 is shut down](screenshots/Screenshot%20(9).png)

## 🔎 Verification

- Confirm that the Network Load Balancing feature is installed on both NLB-01 and NLB-02.
- Confirm that IIS is installed on both NLB hosts.
- Confirm that the NLB cluster uses the multicast operation mode and cluster IP address `10.0.0.100/24`.
- Confirm that NLB-01 is configured with host priority `1` and NLB-02 with host priority `2`.
- Confirm that port rules exist for ports `80` and `443`, with **Both** protocols selected and **None** affinity configured.
- Confirm that both hosts appear in the NLB cluster after convergence.
- Confirm that the IIS default page on NLB-01 displays `NLB-01` and the page on NLB-02 displays `NLB-02`.
- Confirm that the DNS Host (A) record `nlb` in `example.com` points to `10.0.0.100`.
- Browse to `http://nlb.example.com` from DC-01 and confirm that the page initially displays `NLB-01`.
- Shut down NLB-01, browse to the same URL again, and confirm that the page displays `NLB-02`.

## ⚠️ Important Notes

- The NLB cluster IP address is `10.0.0.100`. The individual host addresses are `10.0.0.2` for NLB-01 and `10.0.0.3` for NLB-02.
- The DNS Host (A) record `nlb` points to the cluster IP address, not to either individual host address.
- IIS was already installed on both NLB hosts before the NLB configuration was performed.
- The two IIS pages were customized with different headings to identify which host served the browser request during testing.
- The port-rule wizard was configured with **Both** protocols for ports 80 and 443, as performed in this lab. Standard HTTP and HTTPS web traffic normally use TCP.
- The configured affinity was **None**. Applications that rely on local session state may need a different affinity or shared-state design.
- NLB distributes network traffic; it does not replicate website files or application data. The website content and configuration must be maintained consistently on all participating hosts.
- The practical verification used HTTP through `http://nlb.example.com`. Although a port rule for 443 was configured, this lab did not configure or verify an HTTPS binding or certificate.
- The failover test records the observed result when NLB-01 was shut down: the same DNS name loaded the IIS page displaying NLB-02. It does not represent testing of every possible network, application, or host failure scenario.
- This exercise demonstrates NLB traffic handling for the test IIS page. It does not configure a separate load balancer, shared application storage, or application-level data replication.

## 🎯 Expected Result

- Network Load Balancing is installed on NLB-01 and NLB-02.
- A multicast NLB cluster is created with the shared cluster IP address `10.0.0.100`.
- NLB-01 and NLB-02 join the cluster with host priorities `1` and `2`, respectively.
- Port rules are configured for ports 80 and 443 with Both protocols and None affinity.
- Both IIS hosts display their own identifying heading on the default page.
- The DNS name `nlb.example.com` resolves to the cluster IP address.
- The website initially displays the NLB-01 page.
- After NLB-01 is shut down, the same website address displays the NLB-02 page.

## 🌍 Real-World Use Case

A business hosting a public website may run the same web application on multiple Windows Server IIS hosts and use Network Load Balancing to distribute incoming client requests. If one host becomes unavailable, the remaining hosts can continue serving eligible requests through the shared cluster address. This can improve service availability and allow the organization to add hosts as demand increases. In a production deployment, administrators must also plan for consistent application content, session-state handling, HTTPS certificates, DNS, network switch configuration, health monitoring, and capacity.

## 📌 Outcome

Installed Network Load Balancing on NLB-01 and NLB-02, with IIS already present on both servers. Created a multicast NLB cluster using the shared IP address `10.0.0.100`, configured host priorities `1` and `2`, and added port rules for 80 and 443 with Both protocols and None affinity. Customized the default IIS page on each host to display its server name and created the `nlb` DNS Host (A) record on DC-01 pointing to the cluster address. Verified that `nlb.example.com` initially displayed the NLB-01 page. After shutting down NLB-01, browsed to the same address again and confirmed that the page displayed NLB-02, demonstrating successful NLB host failover during the test.

## 🙏 Acknowledgment

This lab is part of my Windows Server and Active Directory homelab learning journey. Thanks for taking the time to review my documentation.

## ✍️ Author's Note

This lab provided practical experience with installing Network Load Balancing, configuring a multicast cluster, defining port rules, publishing the cluster address through DNS, and using IIS to identify the host responding to a client request. The shutdown test demonstrated how NLB can continue handling the tested website request through another available host.

## ✅ Closing

The two-host NLB cluster was successfully configured with the shared address `10.0.0.100`. The DNS name `nlb.example.com` initially displayed the IIS page from NLB-01 and continued to load the website from NLB-02 after NLB-01 was shut down. This verified the expected host failover behavior in the lab.

