# How to Install and Configure FSLogix Profile Container for Remote Desktop Users

## Windows Server 2025

---

# 📘 Overview

This guide explains how to install and configure **FSLogix Profile Containers** for **Remote Desktop Services (RDS)** users on **Windows Server 2025**.

The document includes:

* FSLogix overview
* Download and installation steps
* Shared profile storage configuration
* Remote Desktop Services installation
* Registry configuration using PowerShell
* Testing user profile container creation

---

# ❓ What is FSLogix?

**FSLogix** is a Microsoft profile management solution designed to improve user profile performance in:

* Remote Desktop Services (RDS)
* Virtual Desktop Infrastructure (VDI)
* Azure Virtual Desktop (AVD)

FSLogix stores user profiles inside a **virtual hard disk (VHD/VHDX)** container mounted during user logon. This provides:

✅ Faster login times
✅ Better profile management
✅ Roaming user profiles
✅ Improved Microsoft 365 application performance
✅ Consistent user experience across sessions

---

# 🌐 Download FSLogix

Open **Microsoft Edge** and download FSLogix from the Microsoft website.

## URL

```text
https://www.microsoft.com/en-us/download/details.aspx?id=108109&msockid=1cea4df413d6655b24cc5ace12ca64e6
```

## Steps

1. Click **Download**
2. The following file will be downloaded:

```text
FSlogix_25.04.zip
```

3. File size is approximately:

```text
90.5 MB
```

---

# 📂 Copy FSLogix File to Remote Desktop Server

Copy the downloaded file:

```text
FSlogix_25.04.zip
```

Now go to the Remote Desktop Server.

---

# 🖥️ Remote Desktop Server Information

The Remote Desktop Server is running:

```text
Windows Server 2025
```

Joined domain name:

```text
xitiztechservice.local
```

The server contains two disks:

```text
Local Disk (C:)
New Volume (D:)
```

---

# 📁 Extract FSLogix Installation Files

## Steps

1. Open:

```text
New Volume (D:)
```

2. Paste the zip file:

```text
FSlogix_25.04.zip
```

3. Open the zip file using **WinRAR**

4. Navigate to the extracted folder:

```text
This PC > New Volume (D:) > FSLogix_25.04 > x64 > Release
```

---

# ⚙️ Install FSLogix

Inside the folder, locate the setup file:

```text
FSLogixAppsSetup
```

Approximate file size:

```text
55,853 KB
```

## Installation Steps

1. Double-click the setup file
2. Tick:

```text
I agree to the license terms and conditions
```

3. Click:

```text
Install
```

4. Wait for the installation to complete
5. After successful installation, click:

```text
Close
```

---

# 📁 Create Shared Folder for FSLogix Profiles

Go back to:

```text
This PC > New Volume (D:)
```

Create a new folder named:

```text
Profiles
```

---

# 🔐 Configure Folder Sharing Permissions

## Steps

1. Right-click the **Profiles** folder
2. Select:

```text
Properties > Sharing > Advanced Sharing
```

3. Tick:

```text
Share this folder
```

4. Click:

```text
Permissions
```

---

## Remove Default Everyone Permission

You will see:

```text
Everyone
```

Remove it.

---

## Add Remote Desktop User Permissions

1. Click:

```text
Add
```

2. Add Remote Desktop user or group with Full Control permissions

Example:

```text
xitiz.basnet
```

3. Click:

```text
Check Names > OK
```

4. Tick the following permissions under **Allow**:

```text
Full Control
Change
Read
```

5. Click:

```text
Apply > OK > Apply > OK > Close
```

---

# 📂 Verify Profiles Folder

Open:

```text
Profiles
```

Currently, the **Profiles** folder will be empty.

---

# 🖥️ Install Remote Desktop Services Role

## Open Server Manager

1. Click Windows Search
2. Search for:

```text
Server Manager
```

3. Open Server Manager

---

# ⚙️ Add Roles and Features

## Steps

1. Click:

```text
Add Roles or Features
```

2. Click:

```text
Next
```

3. Enable the radio button:

```text
Remote Desktop Services Installation
```

4. Click:

```text
Next
```

5. Enable:

```text
Quick Start
```

6. Enable:

```text
Session-based desktop deployment
```

7. Click:

```text
Next
```

8. Click:

```text
Next
```

9. Tick:

```text
Restart the destination server automatically if required
```

10. Click:

```text
Deploy
```

---

# ⏳ Wait for Installation

Wait until the installation completes.

> ⚠️ Note:
> It may take some time to install. This is normal behavior.

After successful installation:

✅ The server will restart automatically.

---

# 🔑 Login After Restart

Login using the server credentials:

```text
Username: admin
Password: ********
```

Click:

```text
Login
```

---

# 📌 Complete Remaining Installation Tasks

1. Open:

```text
Server Manager
```

2. In **View Progress**, the installation status will eventually show:

```text
Succeeded
```

3. Close the progress window
4. Close Server Manager

---

# ⚠️ Remote Desktop License Notification

After installing Remote Desktop Services, you may see the notification:

```text
Remote Desktop license mode is not configured
```

For now:

```text
Leave it and do not configure anything yet.
```

---

# 💻 Open PowerShell as Administrator

1. Search for:

```text
PowerShell
```

2. Right-click
3. Select:

```text
Run as Administrator
```

---

# 🛠️ Create FSLogix Registry Key

Paste the following command into PowerShell:

```powershell
New-Item -Path "HKLM:\SOFTWARE\FSLogix\Profiles" -Force
```

Press:

```text
Enter
```

---

# ✅ Enable FSLogix Profiles

Paste the following command:

```powershell
New-ItemProperty -Path "HKLM:\SOFTWARE\FSLogix\Profiles" -Name "Enabled" -Value 1 -PropertyType DWORD
```

Press:

```text
Enter
```

This enables FSLogix profile management on the server.

---

# 📂 Configure Profile Container Location

## Original Example Command

```powershell
New-ItemProperty -Path "HKLM:\SOFTWARE\FSLogix\Profiles" -Name "VHDLocations" -Value "\\FileServer\FSLogixProfiles" -PropertyType String
```

---

# 🛠️ Modify the Shared Folder Path

Go to:

```text
New Volume (D:) > Profiles
```

Then:

```text
Right Click > Properties > Sharing
```

Look for the network path.

Example:

```text
\\REMOTE-SERVER\Profiles
```

Copy the network path.

---

# 💻 Add VHD Location Registry Entry

Paste the following command into PowerShell:

```powershell
New-ItemProperty -Path "HKLM:\SOFTWARE\FSLogix\Profiles" -Name "VHDLocations" -Value "\\REMOTE-SERVER\Profiles" -PropertyType String
```

Press:

```text
Enter
```

---

# 📂 Verify Profiles Folder Again

Go to:

```text
This PC > New Volume (D:) > Profiles
```

The folder will still currently be empty.

---

# 👥 Verify Remote Desktop User Access

Open:

```text
This PC > Properties > Advanced System Settings > Remote > Select Users
```

The following domain group is automatically added to the Remote Desktop allowed list:

```text
xitiztechservice\Domain Users
```

Click:

```text
OK > OK
```

---

# 🖥️ Connect from Client Computer

Open the client joined computer.

Example user:

```text
xitiz.basnet
```

---

# 🔌 Open Remote Desktop Connection

1. Click Windows Search
2. Search:

```text
Remote Desktop Connection
```

3. Open Remote Desktop Connection

---

# 🖥️ Connect to the Remote Desktop Server

Enter the following:

```text
Computer Name: Remote-Server
```

It will ask for credentials.

Enter:

```text
Password: ******
```

Click:

```text
OK
```

---

# 🔄 FSLogix Profile Loading

After connecting, the login dashboard may display:

```text
Please wait for the FSLogix Apps Services
```

After successful login, the user profile will appear as:

```text
xitiz.basnet
```

---

# 📂 Verify FSLogix Profile Container Creation

Go back to:

```text
This PC > New Volume (D:) > Profiles
```

You will now see a folder similar to:

```text
S-1-2-3-4-765342d-654356d
```

Open the folder.

Inside, you will see:

```text
Profile_xitizbasnet
```

> 📝 Note:
> A virtual hard disk for the user profile has now been created.

You may also see:

```text
Profile_xitizbasnet.vhd.metadata
```

---

# 💽 Verify Virtual Hard Disk Type

1. Right-click:

```text
Profile_xitizbasnet
```

2. Select:

```text
Properties
```

You will see:

```text
Type of file: Hard Disk Image File (.vhd)
```

---

# ✅ Conclusion

FSLogix Profile Container has now been successfully installed and configured on:

```text
Windows Server 2025
```

The Remote Desktop users can now use roaming profile containers stored in:

```text
\\REMOTE-SERVER\Profiles
```

This configuration improves:

* User profile performance
* Login speed
* Profile consistency
* Centralized profile management

---

# 📚 Thank You
