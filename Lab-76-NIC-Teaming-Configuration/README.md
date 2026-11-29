# Lab 76: NIC Teaming Configuration and Load Balancing

## 🎯 Objective

Configure NIC Teaming on two Windows Server 2022 hosts, combine three physical network adapters into a single logical team on each server, select Switch Independent teaming mode with Address Hash load balancing, assign static IP addresses to the team interfaces, and verify network connectivity when two team members are disabled.

## 🖥️ Lab Environment

- 🖥️ **Hypervisor:** VMware Workstation
- 🏢 **Operating System:** Windows Server 2022
- 🌐 **Active Directory Domain:** `example.com`
- 🏢 **Default Gateway and DNS Server:** `10.0.0.1` (DC-01)
- ⚖️ **NIC Team Host 1:** `NLB-01`
- 🔢 **NLB-01 Team IP Address:** `10.0.0.2/24`
- ⚖️ **NIC Team Host 2:** `NLB-02`
- 🔢 **NLB-02 Team IP Address:** `10.0.0.3/24`
- 🔌 **Adapters on Each Host:** Ethernet 0, Ethernet 1, and Ethernet 2
- 🏷️ **Team Name:** `Team-1` on both hosts
- 🔀 **Teaming Mode:** Switch Independent
- ⚖️ **Load Balancing Mode:** Address Hash
- 🔌 **Standby Adapter:** None (all adapters active)
- 🌐 **Network:** VMware VMnet0
- 🛠️ **Tools:** VMware Workstation, Server Manager, NIC Teaming, Network Connections (`ncpa.cpl`), and Command Prompt

## 📚 Theory — NIC Teaming

### What Is NIC Teaming?

NIC Teaming, also known as network interface card teaming or load balancing and failover (LBFO), is a Windows Server feature that combines multiple physical network adapters into one logical team interface.

The team interface is presented to the operating system as a single network connection. Instead of configuring the server's IP settings on an individual team member, administrators configure the IP address and other network settings on the logical team adapter.

NIC Teaming is used to improve network availability and, depending on the teaming and load-balancing configuration, distribute network traffic across multiple physical adapters.

### Why Is NIC Teaming Used?

A server that depends on only one network adapter can lose network connectivity if that adapter, its cable, or its connected network path fails.

NIC Teaming can reduce this single-adapter dependency by allowing multiple network adapters to participate in one team. If a team member becomes unavailable, the remaining active members can continue carrying network traffic, provided that the remaining network path is operational.

NIC Teaming can also distribute traffic across team members. The actual throughput available to an individual connection depends on the selected load-balancing algorithm, traffic patterns, network infrastructure, and adapter capabilities.

### How NIC Teaming Works

NIC Teaming groups multiple physical network adapters into a logical team interface.

- **Physical team members:** The individual network adapters that participate in the team.
- **Team interface:** The logical network adapter created by NIC Teaming. The server's IP configuration is assigned to this interface.
- **Teaming mode:** Determines how the team connects to the network switch and how the team members are organized.
- **Load-balancing mode:** Determines how outgoing traffic is distributed across the available team members.
- **Standby adapter:** An optional adapter reserved for failover rather than normal active traffic handling.

In this lab, each server uses three active adapters in a team named `Team-1`. The team interface receives the server's static IP address.

### NIC Teaming Modes

Windows Server NIC Teaming supports the following teaming modes:

**1. Switch Independent**

In Switch Independent mode, the team members do not need to be connected to the same physical switch, and the switches do not need to coordinate the team configuration. The network switch does not need to know that the adapters are part of a team.

This mode is useful when network adapters connect to independent switches or when switch-side teaming configuration is unavailable. The network design must still provide suitable connectivity and VLAN configuration for the team members.

**2. Static Teaming**

Static Teaming requires the network switch to be configured to identify the ports connected to the team as one logical group. Both the server and switch must be configured consistently.

**3. LACP (Link Aggregation Control Protocol)**

LACP dynamically negotiates link aggregation between the server and a compatible, correctly configured network switch. The switch ports connected to the team must be configured for the corresponding link aggregation group.

This lab uses **Switch Independent** mode. No switch-side link aggregation configuration is required for the team.

### NIC Teaming Load-Balancing Modes

Windows Server NIC Teaming provides different ways to distribute outgoing traffic across team members.

**1. Address Hash**

Address Hash calculates a hash from selected packet attributes, such as source and destination IP addresses and, depending on the selected hash type, transport-layer information. The resulting hash is used to select a team member for outgoing traffic.

This helps keep traffic associated with the same address or connection characteristics on a consistent team member. Different traffic flows can be assigned to different adapters, allowing traffic to be distributed across the team.

Address Hash does not guarantee that every connection will use a different adapter or that one individual connection will combine the bandwidth of all team members.

**2. Hyper-V Port**

Hyper-V Port distributes traffic based on the Hyper-V virtual switch port associated with a virtual machine. This mode is primarily useful when a Hyper-V host has virtual machines connected through its virtual switch.

**3. Dynamic**

Dynamic combines aspects of address-hash and Hyper-V-port distribution. It can distribute outgoing traffic using flow information and can rebalance traffic as conditions change.

This lab uses **Address Hash**, not Dynamic.

### Active and Standby Adapters

NIC Teaming can be configured with all adapters active or with one or more adapters reserved as standby members.

- **All adapters active:** Every selected team member is available to carry traffic. The configured load-balancing algorithm distributes eligible traffic across the active members.
- **Standby adapter:** A selected adapter remains reserved and can take over when an active team member fails.

In this lab, **Standby adapter** is set to **None**, so Ethernet 0, Ethernet 1, and Ethernet 2 are all active members of each team.

### NIC Teaming and Network Redundancy

Redundancy means that an alternative network path remains available when one or more components fail.

When a team member becomes unavailable, NIC Teaming can continue using the remaining active adapters. The team interface retains its configured IP address while the available team members carry the traffic.

For example, a team with three active 1 Gbps adapters may show an aggregate team speed of 3.0 Gbps. If two members are disabled, the displayed team speed can fall to 1.0 Gbps while the remaining adapter continues carrying traffic.

The displayed aggregate speed is not a guarantee that a single network connection can transfer data at the combined rate. Actual throughput depends on traffic distribution and the end-to-end network path.

In this lab, the continuous ping test to the default gateway is used to observe whether connectivity remains available after two team members are disabled.

### NIC Teaming vs. Network Load Balancing (NLB)

NIC Teaming and Network Load Balancing are different Windows Server technologies.

| NIC Teaming | Network Load Balancing |
|---|---|
| Combines multiple network adapters within one server | Distributes incoming client traffic across multiple servers |
| Provides adapter-level redundancy and traffic distribution | Provides host-level traffic distribution and availability for supported services |
| Creates a logical team interface | Uses a shared cluster IP address |
| Configured separately on each server | Configured as a cluster across participating hosts |

In this lab, NIC Teaming is configured independently on NLB-01 and NLB-02. The existing server names do not mean that the two servers are members of one NIC team. Each server has its own separate `Team-1` interface.

### 🌍 Where NIC Teaming Is Used

Organizations use NIC Teaming on Windows servers that require resilient network connectivity or traffic distribution across multiple adapters. For example, a file server or virtualization host may use several network adapters in a team so that network access can continue when an adapter or its connection becomes unavailable. Administrators must also consider switch configuration, VLANs, adapter compatibility, bandwidth requirements, and the network design.

## ⚙️ Lab Configuration

### Step 1 — Add Two Additional Network Adapters to NLB-01

1. Open VMware Workstation.
2. Select the `NLB-01` virtual machine and open **VM Settings**.
3. Add two additional network adapters so that the virtual machine has three network adapters in total.
4. Ensure that the adapters are connected to the lab network, **VMnet0**.
5. Start `NLB-01` if it is not already running.
6. Sign in and open **Server Manager → Local Server**.
7. Confirm that the three network adapters are visible.

**📸 Screenshot 1 — Three network adapters available on NLB-01**

![Three network adapters available on NLB-01](screenshots/Screenshot%20(1).png)

### Step 2 — Add Two Additional Network Adapters to NLB-02

1. Open VMware Workstation.
2. Select the `NLB-02` virtual machine and open **VM Settings**.
3. Add two additional network adapters so that the virtual machine has three network adapters in total.
4. Ensure that the adapters are connected to **VMnet0**.
5. Start `NLB-02` if it is not already running.
6. Sign in and open **Server Manager → Local Server**.
7. Confirm that the three network adapters are visible.

**📸 Screenshot 2 — Three network adapters available on NLB-02**

![Three network adapters available on NLB-02](screenshots/Screenshot%20(2).png)

### Step 3 — Create the NIC Team on NLB-01

1. Sign in to `NLB-01`.
2. Open **Server Manager → Local Server**.
3. Locate **NIC Teaming** and confirm that its status is **Disabled**.
4. Click **Disabled** to open the NIC Teaming console.
5. In the **Teams** section, click the **TASKS** drop-down menu.
6. Select **New Team**.
7. Enter the team name:

   ```text
   Team-1
   ```

8. Under **Member Adapters**, select all three adapters:
   - Ethernet 0
   - Ethernet 1
   - Ethernet 2
9. Expand **Additional properties** (Advanced) and configure the following settings:

   | Setting | Selected value |
   |---|---|
   | Teaming mode | Switch Independent |
   | Load balancing mode | Address Hash |
   | Standby adapter | None (all adapters active) |

10. Review the configuration and click **OK**.
11. A warning message may appear while the team is being created. Allow the configuration to proceed and wait for all three adapters to show **Active** in the NIC Teaming console.
12. Confirm that `Team-1` appears in the Teams section.

**📸 Screenshot 3 — Team-1 created on NLB-01 with all three adapters selected**

![Team-1 created on NLB-01 with all three adapters selected](screenshots/Screenshot%20(3).png)

**📸 Screenshot 4 — NLB-01 Team-1 advanced settings showing Switch Independent and Address Hash**

![NLB-01 Team-1 advanced settings showing Switch Independent and Address Hash](screenshots/Screenshot%20(4).png)

### Step 4 — Configure the Team Interface IP Address on NLB-01

1. On `NLB-01`, open the Run dialog by pressing **Windows + R**.
2. Enter the following command and press Enter:

   ```text
   ncpa.cpl
   ```

3. Locate the new **Team-1** network adapter.
4. Right-click **Team-1** and select **Properties**.
5. Open **Internet Protocol Version 4 (TCP/IPv4)** and select **Use the following IP address**.
6. Configure the following static network settings:

   | Setting | Value |
   |---|---|
   | IP address | `10.0.0.2` |
   | Subnet mask | `255.255.255.0` |
   | Default gateway | `10.0.0.1` |
   | Preferred DNS server | `10.0.0.1` |

7. Click **OK** and close the network adapter properties.
8. Return to **Server Manager → Local Server** and refresh the view.
9. Confirm that NIC Teaming now shows **Enabled** and that `Team-1` displays IP address `10.0.0.2`.

**📸 Screenshot 5 — Static IPv4 configuration on the NLB-01 Team-1 adapter**

![Static IPv4 configuration on the NLB-01 Team-1 adapter](screenshots/Screenshot%20(5).png)

### Step 5 — Create the NIC Team on NLB-02

1. Sign in to `NLB-02`.
2. Open **Server Manager → Local Server**.
3. Click **Disabled** beside NIC Teaming to open the NIC Teaming console.
4. In the **Teams** section, click **TASKS → New Team**.
5. Enter the team name:

   ```text
   Team-1
   ```

6. Select all three member adapters:
   - Ethernet 0
   - Ethernet 1
   - Ethernet 2
7. Expand **Additional properties** (Advanced) and configure:

   | Setting | Selected value |
   |---|---|
   | Teaming mode | Switch Independent |
   | Load balancing mode | Address Hash |
   | Standby adapter | None (all adapters active) |

8. Click **OK**.
9. Allow the warning message, if displayed, and wait until all three adapters show **Active**.
10. Confirm that `Team-1` appears in the Teams section.

**📸 Screenshot 6 — Team-1 created on NLB-02 with all three adapters active**

![Team-1 created on NLB-02 with all three adapters active](screenshots/Screenshot%20(6).png)

### Step 6 — Configure the Team Interface IP Address on NLB-02

1. On `NLB-02`, press **Windows + R**.
2. Enter `ncpa.cpl` and press Enter.
3. Locate the **Team-1** network adapter.
4. Right-click **Team-1**, select **Properties**, and open **Internet Protocol Version 4 (TCP/IPv4)**.
5. Select **Use the following IP address** and configure:

   | Setting | Value |
   |---|---|
   | IP address | `10.0.0.3` |
   | Subnet mask | `255.255.255.0` |
   | Default gateway | `10.0.0.1` |
   | Preferred DNS server | `10.0.0.1` |

6. Click **OK** and close the properties windows.
7. Return to **Server Manager → Local Server** and refresh the view.
8. Confirm that NIC Teaming shows **Enabled** and `Team-1` displays IP address `10.0.0.3`.

**📸 Screenshot 7 — Static IPv4 configuration on the NLB-02 Team-1 adapter**

![Static IPv4 configuration on the NLB-02 Team-1 adapter](screenshots/Screenshot%20(7).png)

### Step 7 — Verify NIC Teaming on Both Servers

1. On each server, open **Server Manager → Local Server**.
2. Refresh the Local Server view.
3. Confirm that NIC Teaming is **Enabled**.
4. Confirm that the team named `Team-1` is displayed.
5. Verify the team interface addresses:
   - NLB-01 — `10.0.0.2`
   - NLB-02 — `10.0.0.3`
6. Open the NIC Teaming console on each server and verify that Ethernet 0, Ethernet 1, and Ethernet 2 are active members of the team.

**📸 Screenshot 8 — NIC Teaming enabled and Team-1 displayed on both servers**

![NIC Teaming enabled and Team-1 displayed on both servers](screenshots/Screenshot%20(8).png)

### Step 8 — Test Team Connectivity and Adapter Redundancy on NLB-01

1. Sign in to `NLB-01`.
2. Open **Network Connections** by pressing **Windows + R**, entering `ncpa.cpl`, and pressing Enter.
3. Right-click the **Team-1** adapter and select **Status**.
4. Observe the displayed connection speed. With all three 1 Gbps adapters active, the team status displayed **3.0 Gbps**.
5. Open Command Prompt.
6. Start a continuous ping to the default gateway:

   ```cmd
   ping 10.0.0.1 -t
   ```

7. Leave the continuous ping running.
8. Return to Network Connections.
9. Right-click **Ethernet 0** and select **Disable**.
10. Repeat the same action for **Ethernet 1**.
11. Leave **Ethernet 2** enabled as the remaining active team member.
12. Return to Command Prompt and observe the continuous ping. In this test, the ping continued without a dropped packet.
13. Open the **Team-1 Status** window again.
14. Observe that the displayed team speed decreased from **3.0 Gbps** to **1.0 Gbps** after two adapters were disabled.

**📸 Screenshot 9 — NLB-01 Team-1 showing 3.0 Gbps before disabling adapters**

![NLB-01 Team-1 showing 3.0 Gbps before disabling adapters](screenshots/Screenshot%20(9).png)

**📸 Screenshot 10 — Continuous ping to 10.0.0.1 continuing after Ethernet 0 and Ethernet 1 are disabled**

![Continuous ping to 10.0.0.1 continuing after Ethernet 0 and Ethernet 1 are disabled](screenshots/Screenshot%20(10).png)

**📸 Screenshot 11 — NLB-01 Team-1 showing 1.0 Gbps with one adapter remaining active**

![NLB-01 Team-1 showing 1.0 Gbps with one adapter remaining active](screenshots/Screenshot%20(11).png)

## 🔎 Verification

- Confirm that NLB-01 and NLB-02 each have three network adapters: Ethernet 0, Ethernet 1, and Ethernet 2.
- Confirm that each server has its own independent NIC team named `Team-1`.
- Confirm that both teams use **Switch Independent** teaming mode.
- Confirm that both teams use **Address Hash** load balancing mode.
- Confirm that **Standby adapter** is set to **None**, with all three adapters active during normal operation.
- Confirm that NLB-01's Team-1 interface uses `10.0.0.2/24`.
- Confirm that NLB-02's Team-1 interface uses `10.0.0.3/24`.
- Confirm that both team interfaces use `10.0.0.1` as the default gateway and preferred DNS server.
- Confirm that Server Manager reports NIC Teaming as **Enabled** on both servers.
- On NLB-01, observe the Team-1 status at 3.0 Gbps before disabling team members.
- Confirm that the continuous ping to `10.0.0.1` continues without packet loss during the recorded test after Ethernet 0 and Ethernet 1 are disabled.
- Confirm that Team-1 reports 1.0 Gbps with Ethernet 2 remaining active.

## ⚠️ Important Notes

- NIC Teaming was configured separately on NLB-01 and NLB-02. Each server has its own team named `Team-1`; the two servers are not members of one shared NIC team.
- The load-balancing mode used in this lab is **Address Hash**, not Dynamic.
- All three adapters were selected as active members. No standby adapter was configured.
- The IP address was assigned to the logical `Team-1` interface, not to the individual physical team members.
- The initial blank status/details observed on an individual physical adapter was not used as the server's team IP configuration. The static IP settings were applied to the Team-1 interface.
- The observed 3.0 Gbps and 1.0 Gbps values are the speeds displayed in the Team-1 Status window. They should not be interpreted as a guarantee of single-connection throughput.
- The redundancy test was performed on NLB-01. Ethernet 0 and Ethernet 1 were disabled while Ethernet 2 remained enabled. The continuous ping to `10.0.0.1` continued without a dropped packet during this test.
- The test demonstrates connectivity continuity in this lab scenario. It does not prove that every possible adapter, cable, switch, or network failure will be lossless.
- Disabling the two adapters was a test action. Re-enable them after capturing the required evidence if you want to return NLB-01 to its original three-active-adapter configuration.

## 🎯 Expected Result

- NLB-01 and NLB-02 each have three network adapters.
- A separate `Team-1` NIC team is created on each server.
- Both teams use Switch Independent mode and Address Hash load balancing.
- All three adapters are active members, with no standby adapter.
- The NLB-01 team interface is configured with `10.0.0.2/24`, and the NLB-02 team interface is configured with `10.0.0.3/24`.
- NIC Teaming is enabled on both servers and the Team-1 interface is visible in Server Manager.
- On NLB-01, the Team-1 status displays 3.0 Gbps with all three adapters active.
- After Ethernet 0 and Ethernet 1 are disabled, the remaining adapter continues carrying the tested traffic, the continuous ping remains uninterrupted in the recorded test, and the displayed team speed decreases to 1.0 Gbps.

## 🌍 Real-World Use Case

A business may configure NIC Teaming on a Windows file server, application server, or virtualization host to reduce dependence on a single network adapter. With multiple active adapters, the server can continue communicating through the remaining team members if an adapter or its network path becomes unavailable. Address Hash can distribute eligible outgoing traffic flows across the team. A production design should also consider independent network paths, switch and VLAN configuration, adapter drivers, monitoring, and the application's bandwidth and availability requirements.

## 📌 Outcome

Created a separate NIC team named `Team-1` on NLB-01 and NLB-02, each using Ethernet 0, Ethernet 1, and Ethernet 2. Configured both teams with Switch Independent mode, Address Hash load balancing, and no standby adapter. Assigned `10.0.0.2/24` to the NLB-01 team interface and `10.0.0.3/24` to the NLB-02 team interface, using `10.0.0.1` as the default gateway and preferred DNS server. On NLB-01, verified a displayed team speed of 3.0 Gbps with all three adapters active. After disabling Ethernet 0 and Ethernet 1, the continuous ping to `10.0.0.1` continued without packet loss and the displayed team speed decreased to 1.0 Gbps, demonstrating connectivity continuity with one team member remaining active.

## 🙏 Acknowledgment

This lab is part of my Windows Server and Active Directory homelab learning journey. Thanks for taking the time to review my documentation.

## ✍️ Author's Note

This lab provided practical experience with configuring NIC Teaming on Windows Server 2022. Creating a three-adapter team on each server helped demonstrate the role of teaming mode, load-balancing mode, and active team members. The adapter-disable test showed how the logical team interface can maintain connectivity through a remaining active adapter.

## ✅ Closing

NIC Teaming was successfully configured on both NLB-01 and NLB-02 using Switch Independent mode and Address Hash load balancing. The NLB-01 redundancy test showed that connectivity to the default gateway continued when two of the three team adapters were disabled, while the displayed team speed decreased from 3.0 Gbps to 1.0 Gbps.
