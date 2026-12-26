# Lab 87: Server Core and Remote Administration

## 🎯 Objective

Install Windows Server 2022 Standard Evaluation using the Server Core installation option, configure its network settings, join it to the existing `example.com` domain, and manage it remotely from DC-01. Install the DHCP Server role on WS-CORE, then use the DHCP management tools on DC-01 to add the server and create and activate an IPv4 scope.

## 🖥️ Lab Environment

- 🖥️ **Hypervisor:** VMware Workstation
- 🏢 **Operating System:** Windows Server 2022 Standard Evaluation (Server Core)
- 🌐 **Active Directory Domain:** `example.com`
- 🖥️ **Root Domain Controller:** `DC-01` — `10.0.0.1`
- 🖥️ **Server Core Host:** `WS-CORE` — `10.0.0.5`
- 🌐 **WS-CORE Subnet Mask:** `255.255.255.0`
- 🚪 **Default Gateway:** `10.0.0.1`
- 🔎 **Preferred DNS Server:** `10.0.0.1` (DC-01)
- 🧩 **Installed Server Role:** DHCP Server
- 🌐 **DHCP IPv4 Scope:** `Scope-2`
- 📡 **Scope Address Range:** `192.168.1.1` – `192.168.1.254`
- 🚪 **Scope Default Gateway:** `192.168.1.1`
- 🛠️ **Tools:** SConfig, Command Prompt, Server Manager, Add Roles and Features Wizard, DHCP Manager, and Active Directory Users and Computers (ADUC)

## 📚 Theory — Windows Server Core and Remote Administration

### 1. What Is Windows Server Core?

Windows Server Core is a minimal installation option for Windows Server. Unlike the Desktop Experience installation, Server Core does not provide the full graphical desktop shell. Administrators primarily configure and manage the server through command-line tools, PowerShell, SConfig, and remote management utilities.

Because it installs a smaller set of components, Server Core generally has a smaller servicing footprint and reduced local interface requirements. It is commonly used for infrastructure workloads where administrators can perform day-to-day management remotely.

### 2. Server Core vs. Desktop Experience

Windows Server provides different installation options depending on the required management approach.

| Feature | Server Core | Desktop Experience |
|---|---|---|
| Full graphical desktop | Not included | Included |
| Local management | SConfig, Command Prompt, PowerShell | GUI tools, PowerShell, Command Prompt |
| Remote management | Supported | Supported |
| Local resource footprint | Generally smaller | Generally larger |
| Typical administration | Command-line and remote tools | GUI and command-line tools |

The choice depends on application compatibility, operational requirements, administrator experience, and the available remote-management infrastructure.

### 3. SConfig for Initial Server Configuration

SConfig is a text-based configuration utility available on Windows Server Core. It provides a menu for common initial configuration tasks, such as:

- Joining or leaving a domain or workgroup.
- Configuring network adapter settings and DNS servers.
- Changing the computer name.
- Configuring Windows Update settings.
- Enabling remote management and other server settings.
- Opening command-line tools and restarting or shutting down the server.

In this lab, SConfig was used to configure the static IPv4 address and preferred DNS server, join the domain, rename the server, and enable the server's response to ping.

### 4. Remote Server Administration

Remote administration allows an administrator to manage a server from another computer instead of performing every task locally. Windows Server tools such as Server Manager and role-specific management consoles can connect to supported remote servers.

For remote management to work, the target server must have appropriate network connectivity, name resolution, firewall configuration, management services, and user permissions. The administrator must also use credentials authorized to perform the requested task.

In this lab, WS-CORE was added to Server Manager on DC-01. The DHCP Server role was then installed on the selected remote server through the Add Roles and Features Wizard.

### 5. DHCP Server Role and DHCP Management Tools

The **DHCP Server** role provides automatic IPv4 address configuration to DHCP clients. A DHCP scope defines the pool of addresses that a DHCP server can offer to clients on a particular subnet. Scope options can provide additional network settings, such as the default gateway and DNS servers.

The DHCP Server role and its management tools are separate components:

- **DHCP Server role:** Provides the DHCP service on the server that handles client requests.
- **DHCP management tools:** Provide the administrative console and tools used to manage DHCP servers remotely.

This lab installs the DHCP Server role on WS-CORE and installs DHCP Server Tools on DC-01. The DHCP console on DC-01 is then used to add WS-CORE and create the `Scope-2` IPv4 scope remotely.

### 6. DHCP Authorization in an Active Directory Domain

In an Active Directory domain, a Windows DHCP server must be authorized in Active Directory before it can lease addresses to domain clients. Authorization helps prevent unauthorized DHCP servers from distributing incorrect network configuration.

The DHCP post-installation configuration wizard can perform the authorization step using an account with the required permissions. In this lab, the post-installation configuration was completed using `EXAMPLE\\Administrator`, and WS-CORE appeared online and activated in the management view.

### 7. IPv4 Scope, Address Range, and Scope Options

A DHCP scope defines the IPv4 subnet and the range of addresses available for lease. The subnet mask identifies the network portion of an address, while scope options provide clients with additional configuration.

The scope created in this lab uses:

| Scope Setting | Value |
|---|---|
| Scope Name | `Scope-2` |
| Start IP Address | `192.168.1.1` |
| End IP Address | `192.168.1.254` |
| Subnet Mask | `255.255.255.0` |
| Prefix Length | `/24` |
| Router (Default Gateway) | `192.168.1.1` |
| Activation | Active |

The `192.168.1.0/24` scope represents a different subnet from the `10.0.0.0/24` network used by DC-01 and WS-CORE in this lab. Creating and activating the scope in the DHCP console demonstrates remote scope administration; it does not by itself demonstrate that a client on that subnet received a lease.

## ⚙️ Lab Configuration

### Step 1 — Install Windows Server 2022 Server Core

1. Create a new virtual machine in VMware Workstation and begin the Windows Server 2022 installation.
2. On the operating-system selection page, select:

   **Windows Server 2022 Standard Evaluation**

3. Complete the installation.
4. When the server displays **Press Ctrl+Alt+Del to Unlock**, send the required key combination.
5. At the password-change prompt, click **OK**.
6. Enter a new Administrator password and confirm it.
7. When Windows confirms that the password has been changed, click **OK**.
8. Wait for SConfig to load. Confirm that the welcome screen identifies Windows Server 2022 Standard Evaluation.

**📸 Screenshot 1 — Windows Server 2022 Standard Evaluation Server Core with SConfig**

![Windows Server 2022 Server Core and SConfig](Screenshots/Screenshot%20(6).png)

### Step 2 — Configure the Static IPv4 Address

1. In SConfig, enter `8` to open **Network Settings**.
2. At **Select network adapter index**, enter `1`.
3. Select **Set network adapter address**.
4. Choose `S` for a static IP address.
5. Enter the following network configuration:

   | Setting | Value |
   |---|---|
   | Static IP Address | `10.0.0.5` |
   | Subnet Mask | `255.255.255.0` |
   | Default Gateway | `10.0.0.1` |

6. Return to Network Settings and select **Set DNS servers**.
7. Select network adapter `1`.
8. Enter `10.0.0.1` as the preferred DNS server. Leave the alternate DNS server blank.
9. Return to Network Settings and verify the IP address, subnet mask, default gateway, and preferred DNS server.

**📸 Screenshot 2 — WS-CORE static IPv4 and DNS configuration**

![WS-CORE network configuration](Screenshots/Screenshot%20(13).png)

### Step 3 — Verify Network Connectivity and Join the Domain

1. From the SConfig menu, enter `15` to open Command Prompt.
2. Test connectivity to DC-01:

   ```cmd
   ping 10.0.0.1
   ```

3. Test DNS name resolution and connectivity using the domain controller's FQDN:

   ```cmd
   ping dc-01.example.com
   ```

4. Return to SConfig and select **Domain/Workgroup**.
5. Choose `D` to join a domain.
6. Enter the domain name:

   `example.com`

7. When prompted for an authorized account, enter:

   `administrator@example.com`

8. Enter the account password.
9. When asked whether to change the computer name before restarting, enter `Y`.
10. Enter the new computer name:

    `WS-CORE`

11. When prompted, provide the authorized domain account password again.
12. At **Restart now?**, enter `Y`.
13. After the restart, verify that the computer name is `WS-CORE` and the domain is `example.com`.
14. On DC-01, open **Server Manager → Tools → Active Directory Users and Computers**.
15. Open the **Computers** container and verify that the `WS-CORE` computer account is present.

**📸 Screenshot 3 — WS-CORE successfully joined to example.com**

![WS-CORE domain membership](Screenshots/Screenshot%20(17).png)

### Step 4 — Enable Remote Administration and Add WS-CORE to Server Manager

1. Sign in to WS-CORE using the domain account:

   `administrator@example.com`

2. In SConfig, select **Configure Remote Management**.
3. Select **Enable server response to ping** and enable the response.
4. On DC-01, open **Server Manager**.
5. From the Dashboard, select **Add other servers to manage** (or **Add servers**, depending on the displayed view).
6. On the **Find** tab, click **Find Now**.
7. Select `WS-CORE` and click **OK**.
8. Open **All Servers** and verify that WS-CORE is listed with IP address `10.0.0.5`.

**📸 Screenshot 4 — WS-CORE added to Server Manager on DC-01**

![WS-CORE listed in Server Manager](Screenshots/Screenshot%20(26).png)

### Step 5 — Install the DHCP Server Role Remotely

1. On DC-01, open **Server Manager → Manage → Add Roles and Features**.
2. Continue to **Server Selection**.
3. Select the remote server:

   `WS-CORE.example.com`

4. Continue to **Server Roles** and select **DHCP Server**.
5. Proceed through the wizard.
6. On **Confirmation**, select **Restart the destination server automatically if required**.
7. Click **Install**.
8. Wait for the DHCP Server role installation to complete.
9. Select **Complete DHCP configuration**.
10. Leave **Use the following user's credentials** set to `EXAMPLE\\Administrator`.
11. Click **Commit** and wait for the post-installation configuration to complete.
12. Return to Server Manager and select **DHCP**.
13. Verify that WS-CORE is shown online and activated.

**📸 Screenshot 5 — DHCP Server role installed and WS-CORE activated**

![DHCP Server installed on WS-CORE](Screenshots/Screenshot%20(32).png)

### Step 6 — Install DHCP Server Tools on DC-01

1. On DC-01, open **Server Manager → Manage → Add Roles and Features**.
2. Continue to **Server Selection** and select:

   `DC-01.example.com`

3. Continue to **Features**.
4. Expand:

   **Remote Server Administration Tools → Role Administration Tools**

5. Select **DHCP Server Tools**.
6. Continue through the wizard and install the feature.
7. Click **Close** after installation completes.

### Step 7 — Add WS-CORE to the DHCP Management Console

1. On DC-01, open **Server Manager → Tools → DHCP**.
2. Right-click **DHCP** in the console tree and select **Add Server**.
3. Select `WS-CORE.example.com` as the authorized DHCP server.
4. Click **OK**.
5. Wait for the server to appear in the DHCP console.
6. Expand WS-CORE and verify that its IPv4 node is available.

**📸 Screenshot 6 — WS-CORE available in the DHCP management console on DC-01**

![WS-CORE managed remotely through DHCP Manager](Screenshots/Screenshot%20(39).png)

### Step 8 — Create and Activate the Scope-2 IPv4 Scope

1. In DHCP Manager on DC-01, expand WS-CORE.
2. Right-click **IPv4** and select **New Scope**.
3. In the New Scope Wizard, enter the scope name:

   `Scope-2`

4. Configure the address range:

   | Setting | Value |
   |---|---|
   | Start IP Address | `192.168.1.1` |
   | End IP Address | `192.168.1.254` |
   | Length | `24` |
   | Subnet Mask | `255.255.255.0` |

5. Continue to **Configure DHCP Options**.
6. Enter the router (default gateway) address:

   `192.168.1.1`

7. Click **Add**, then continue through the wizard.
8. At **Activate Scope**, select **Yes, I want to activate this scope now**.
9. Complete the wizard.
10. Expand IPv4 and verify that `Scope-2` appears with an active status.

**📸 Screenshot 7 — Scope-2 created and active on WS-CORE**

![Active Scope-2 IPv4 scope in DHCP Manager](Screenshots/Screenshot%20(46).png)

## 🔎 Verification

- Confirm that Windows Server 2022 Standard Evaluation was installed using the Server Core option.
- Confirm that SConfig displayed the configured static IP address `10.0.0.5`, subnet mask `255.255.255.0`, gateway `10.0.0.1`, and preferred DNS server `10.0.0.1`.
- Confirm that both `ping 10.0.0.1` and `ping dc-01.example.com` succeeded.
- Confirm that WS-CORE joined the `example.com` domain and the computer account appeared in ADUC.
- Confirm that WS-CORE was added to Server Manager on DC-01.
- Confirm that the DHCP Server role was installed remotely and post-installation configuration completed.
- Confirm that WS-CORE appeared online and activated in Server Manager.
- Confirm that DHCP Server Tools were installed on DC-01 and WS-CORE was added to DHCP Manager.
- Confirm that `Scope-2` was created with the `192.168.1.1`–`192.168.1.254` range, a `/24` subnet mask, and router option `192.168.1.1`.
- Confirm that `Scope-2` appeared as active under WS-CORE → IPv4.

## 🎯 Expected Result

Windows Server 2022 Standard Evaluation is installed as Server Core, configured with a static network address, and joined to the `example.com` domain as `WS-CORE`.

From DC-01, Server Manager and the DHCP management console can connect to and administer WS-CORE. The DHCP Server role is installed and activated on WS-CORE, and the `Scope-2` IPv4 scope is created and activated remotely with the configured `192.168.1.0/24` address range and router option.

## 🌍 Real-World Use Case

Organizations often deploy Windows Server Core for infrastructure workloads that do not require a full graphical desktop. A smaller installation can reduce the number of components that need routine servicing, while centralized remote administration allows IT teams to manage servers from dedicated management systems.

For example, an administrator can deploy a Server Core machine as a DHCP server in a branch office and manage its role, scopes, and options remotely from an administrative workstation or management server. This approach reduces the need to interactively sign in to each infrastructure server.

## 📌 Outcome

Successfully installed Windows Server 2022 Standard Evaluation using the Server Core option, configured WS-CORE with static IPv4 and DNS settings, verified connectivity to DC-01, and joined the `example.com` domain. Verified the computer account in Active Directory Users and Computers.

Added WS-CORE to Server Manager on DC-01, installed the DHCP Server role remotely, and completed DHCP post-installation configuration. Installed DHCP Server Tools on DC-01, added WS-CORE to DHCP Manager, and remotely created and activated the `Scope-2` IPv4 scope using the `192.168.1.1`–`192.168.1.254` address range and `192.168.1.1` router option.

## 🙏 Acknowledgment

This lab is part of my Active Directory homelab learning journey. Thanks for taking the time to review my documentation.

## ✍️ Author's Note

This lab demonstrates the Server Core installation option and a practical remote-management workflow. The server was configured through SConfig, while the DHCP Server role and IPv4 scope were administered from DC-01 using Server Manager and DHCP Manager.

The configured DHCP scope belongs to the separate `192.168.1.0/24` subnet. This exercise verifies remote scope creation and activation; a DHCP client lease from that subnet was not part of this demonstration.

## ✅ Closing

Windows Server 2022 Server Core was successfully deployed as WS-CORE, joined to the existing Active Directory domain, and managed remotely from DC-01. The DHCP Server role was installed and activated, and the `Scope-2` IPv4 scope was created and activated through the remote DHCP management console.
