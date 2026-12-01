# Lab 39: Local User Profiles

## 🎯 Objective

Understand how Windows creates and maintains separate local user profiles for domain users. Compare a user's Desktop with a folder created directly under the C: drive, and verify how another domain user can see and create files in that shared location.

## 🖥️ Lab Environment

- 🖥️ **Hypervisor:** VMware Workstation
- 🏢 **Domain Controller:** Windows Server 2022 — `DC-01`
- 💻 **Client Machine:** Windows 10 domain-joined client
- 🌐 **Domain Name:** `example.com`
- 👤 **Domain Users:** `user_profile1` and `user_profile2`
- 📁 **Desktop Folder:** `My personal`
- 📂 **C: Drive Folder:** `C:\My personal Document`

## 📚 Theory

### What Is a Local User Profile?

A local user profile is a collection of user-specific files and settings that Windows maintains on a particular computer. When a user signs in for the first time, Windows creates a profile for that account. It stores personal settings and folders such as Desktop, Documents, Downloads, and AppData.

On a typical Windows installation, local profiles are stored under:

`C:\Users\<username>`

For example, the profile for a user named `user_profile1` is normally located under `C:\Users\user_profile1`. The Desktop folder belongs to that user's profile, so files and folders saved there are normally separate from another user's Desktop on the same computer.

### Separate Profiles for Different Domain Users

Even when multiple domain users sign in to the same domain-joined workstation, Windows maintains a separate local profile for each user account. Each profile contains its own user-specific Desktop items, application settings, and personal data.

In this lab, `user_profile1` and `user_profile2` sign in to the same Windows 10 client. The Desktop folder created by `user_profile1` is stored in that user's profile and therefore does not automatically appear on `user_profile2`'s Desktop.

### Profile Folders vs. Folders Outside a User Profile

A folder created inside a user's profile, such as on the Desktop, is associated with that user's profile. A folder created directly under the root of the C: drive, such as `C:\My personal Document`, is outside the individual profile directories.

Whether another user can view, open, or modify that folder depends on its NTFS permissions and the access rights inherited from its parent location. Being outside a user profile does not automatically make a folder shared or accessible to everyone. In this lab, the second domain user is able to create a file in the test folder, demonstrating the permissions present in this lab environment.

### Local Profiles vs. Roaming User Profiles

A local profile is maintained on the individual Windows computer where the user signs in. A roaming user profile, by contrast, is configured with a profile path on a network location so that profile data can be made available across supported domain-joined computers when the user signs in.

This lab demonstrates local profile behavior. The next lab explores Roaming User Profiles and how a centrally stored profile can be used across computers.

## ⚙️ Lab Configuration

### Step 1 — Create two domain users

1. On `DC-01`, open **Active Directory Users and Computers**.
2. Create two domain user accounts:
   - `user_profile1`
   - `user_profile2`
3. Use these accounts for the local profile demonstration on the Windows 10 client.

### Step 2 — Sign in as user_profile1

1. On the Windows 10 client, sign in to the `example.com` domain using `user_profile1`.
2. On the Desktop, create a folder named:

   `My personal`

3. Open the C: drive and create another folder directly under its root named:

   `My personal Document`

4. Sign out of the client.

**📸 Screenshot — Desktop folder created by user_profile1**

![image alt](screenshots/Screenshot%20(2).png)

**📸 Screenshot — My personal Document folder created directly under C:\**

![image alt](screenshots/Screenshot%20(3).png)

### Step 3 — Sign in as user_profile2

1. Sign in to the same Windows 10 client using `user_profile2`.
2. Check the Desktop and observe that the **My personal** folder created by `user_profile1` is not present in this user's Desktop.
3. Open the C: drive.
4. Locate and open:

   `C:\My personal Document`

5. Inside this folder, create a text file and enter the following message:

   `I'm user_profile2 can access the My personal Document created by user_profile1`

6. Save the text file and sign out.

**📸 Screenshot — user_profile2 Desktop showing no My personal folder**

![image alt](screenshots/Screenshot%20(4).png)

**📸 Screenshot — Text file created by user_profile2 inside My personal Document**

![image alt](screenshots/Screenshot%20(5).png)

### Step 4 — Sign in again as user_profile1

1. Sign in to the Windows 10 client again using `user_profile1`.
2. Open the C: drive.
3. Open **My personal Document**.
4. Observe that the text file created by `user_profile2` is present.

**📸 Screenshot — user_profile1 viewing the text file created by user_profile2**

![image alt](screenshots/Screenshot%20(6).png)

## 🔎 Verification

- Confirm that both domain accounts, `user_profile1` and `user_profile2`, were created.
- Confirm that the Desktop folder created by `user_profile1` is not displayed on `user_profile2`'s Desktop.
- Confirm that both users can see the folder created directly under the C: drive in this lab.
- Confirm that `user_profile2` can create and save a text file in **My personal Document**.
- Sign in again as `user_profile1` and confirm that the text file created by `user_profile2` is visible.

## 🎯 Expected Result

Windows maintains separate local user profiles for `user_profile1` and `user_profile2`. The Desktop folder created by `user_profile1` is not shown on `user_profile2`'s Desktop. However, the folder created directly under the C: drive is visible to `user_profile2`, who can create a text file there. When `user_profile1` signs in again, the file created by `user_profile2` is visible in the same folder.

## 🌍 Real-World Use Case

On a shared Windows workstation, each user has an individual local profile containing user-specific Desktop items and settings. Folders created outside those individual profile locations may be accessible to other users, depending on their configured access. This lab demonstrates the difference through two domain accounts on the same client.

## 📌 Outcome

Created two domain users and tested their local profiles on a Windows 10 domain-joined client. Verified that the Desktop contents were separate, while both users could access the **My personal Document** folder under the C: drive. Confirmed that a text file created by `user_profile2` was visible when `user_profile1` signed in again.

## 🙏 Acknowledgment

This lab is part of my Active Directory homelab learning journey. Thanks for taking the time to review my documentation.

## ✍️ Author's Note

This exercise focuses on observing local user profile behavior and the difference between profile-based Desktop content and a folder created directly under the system drive. The next lab will explore **Roaming User Profiles**.

## ✅ Closing

The local profile demonstration was completed successfully. Separate Desktop environments were observed for the two domain users, while the test folder under the C: drive was accessible across their sign-in sessions.
