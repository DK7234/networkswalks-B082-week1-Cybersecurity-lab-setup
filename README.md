<div align="center">

# 🔐 Cybersecurity Lab Environment Setup

**Building an isolated virtual lab for penetration testing and ethical hacking practice**
</div>

---

## 📌 Project Overview

This project focuses on setting up a **virtual cybersecurity and penetration-testing laboratory** using VirtualBox and Kali Linux.

The purpose of the lab is to create a controlled environment where cybersecurity tools, network scanning, reconnaissance, vulnerability assessment, and other security-testing activities can be performed safely and repeatedly.

The lab is configured on a private virtual network so that additional machines can be added later and used as targets for authorized security testing.

---

## 🎯 Objectives

The main objectives of this project are to:

- Install and configure VirtualBox.
- Import Kali Linux as a virtual machine.
- Create a private **NAT Network** for the cybersecurity lab.
- Configure network connectivity for Kali Linux.
- Verify network connectivity and DNS resolution.
- Take a clean VM snapshot for recovery.
- Document the complete setup process.
- Prepare the environment for future cybersecurity projects.

---

## 🛡️ Purpose of the Lab

The lab provides an isolated and controlled environment for cybersecurity learning and authorized security testing.

It can be used for activities such as:

- Network reconnaissance
- Port scanning
- Vulnerability assessment
- Packet analysis
- Web security testing
- Exploitation practice
- Security-tool experimentation

⚠️ **Important:** This laboratory must only be used for systems that you own or have explicit permission to test. Do not use the lab or its tools to attack unauthorized systems.

---

## 🏗️ Lab Architecture

![Kali Linux desktop running inside VirtualBox](8-screenshot-kali-desktop.png)

Additional target machines can be added to the same virtual network in future projects.

---

## ⚙️ Lab Configuration

| 🧩 Component       | ⚙️ Configuration        |
| ------------------ | ------------------------ |
| 🖥️ Host OS         | Windows 11           |
| 🧰 Hypervisor      | VirtualBox 7.2.14        |
| 🐉 Security OS     | Kali Linux 2026.2        |
| 🧠 Kali RAM        | 2048 MB                  |
| 🧠 Kali CPUs       | 2 vCPUs                  |
| 💾 Kali Disk       | 80.09 GB (SATA)          |
| 🌐 Virtual Network | NAT Network               |
| 📡 Network Address | 10.0.2.0/24               |
| 🐧 Kali IP Address | 10.0.2.2/24 (Manual/Static)  |
| 🚪 Default Gateway | 10.0.2.1                 |
| 🌍 DNS Server      | 8.8.8.8                  |

---

# 🪜 Lab Setup Procedure

## Step 1. Install VirtualBox

Oracle VirtualBox 7.2.14 was downloaded and installed as the hypervisor.

![VirtualBox 7.2.14 installer completing](1-screenshot-virtualbox-installer.png)

**Tool:** Oracle VirtualBox 7.2.14

---

## Step 2. Create the NAT Network

A dedicated NAT Network was created in VirtualBox under **Network → NAT Networks**.

Configuration:
```text
Network Name: NatNetwork
IPv4 Prefix:  10.0.2.0/24
DHCP:         Enabled
IPv6:         Disabled
```

![NAT Network configuration screen](2-screenshot-nat-network-settings.png)

A **NAT Network** was selected because multiple virtual machines connected to the same NAT Network can communicate with one another while also having outbound network connectivity.

This will allow future attacker and target VMs to communicate within the lab.

---

## Step 3. Download and Extract Kali Linux

The Kali Linux 2026.2 VirtualBox image was downloaded from the official Kali Linux website as a `.7z` archive and extracted using 7-Zip.

![Extracting the Kali Linux VirtualBox archive with 7-Zip](3-screenshot-7zip-extract.png)

**Tool:** 7-Zip
**Archive:** `kali-linux-2026.2-virtualbox-amd64.7z`

---

## Step 4. Import Kali Linux

The extracted Kali Linux virtual machine was imported into VirtualBox Manager.

![VirtualBox Manager before importing the VM](4-screenshot-virtualbox-manager-empty.png)

![Selecting the Kali Linux .vbox file to import](5-screenshot-select-vm-file.png)

The imported VM's specs:

```text
Name:        kali-linux-2026.2-virtualbox-amd64
OS:          Debian (64-bit)
RAM:         2048 MB
Processors:  2
Disk:        80.09 GB (SATA)
```

![Imported Kali VM details](6-screenshot-vm-details.png)

---

## Step 5. Attach the VM to the NAT Network

The VM's network adapter was configured to use the NAT Network created in Step 2.

```text
Adapter 1
Attached to:      NAT Network
Network:          NatNetwork
Adapter Type:     Intel PRO/1000 MT Desktop (82540EM)
Promiscuous Mode: Allow All
```

![Network adapter settings attached to NatNetwork](7-screenshot-network-adapter-settings.png)

A shared folder can also be configured here for transferring files between the host operating system and the Kali VM.

---

## Step 6. Boot Kali Linux

The VM was started and Kali Linux booted successfully to the desktop.

![Kali Linux desktop after first boot](8-screenshot-kali-desktop.png)

---

## Step 7. Configure the Kali Linux Network

The Kali Linux network connection was opened and IPv4 settings were reviewed/configured.

![Manual IPv4 settings for Wired connection 1](9-screenshot-ipv4-settings.png)

The interface was then verified with `ifconfig`:

```bash
ifconfig
```

```text
eth0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
      inet 10.0.2.2  netmask 255.255.255.0  broadcast 10.0.2.255
      ether 08:00:27:5a:87:bc  txqueuelen 1000  (Ethernet)
```

![ifconfig output showing eth0 with an assigned IP](10-screenshot-ifconfig.png)

---

## Step 8. Reset the Interface and Test Connectivity

The interface was cycled down/up to apply the network changes cleanly:

```bash
sudo ifconfig eth0 down
sudo ifconfig eth0 up
```

![Cycling eth0 down and up](11-screenshot-interface-cycle.png)

Connectivity was then confirmed with a ping to Google's public DNS server:

```bash
ping 8.8.8.8
```

```text
5 packets transmitted, 5 received, 0% packet loss, time 4035ms
rtt min/avg/max/mdev = 10.805/16.466/33.765/8.695 ms
```

![Successful ping to 8.8.8.8 with 0% packet loss](12-screenshot-ping-success.png)

Internet access was further verified by opening Firefox and loading Google.

![Firefox loading google.com inside Kali](13-screenshot-firefox-google.png)

---

## Step 9. Create a Clean VM Snapshot

After confirming the network was working correctly, a VirtualBox snapshot was created as a recovery baseline.

```text
Snapshot Name: My Fresh Kali Linux
Description:   I have setup the IP Addresses and the Internet is working very well.
```

![Taking a snapshot of the Kali VM](14-screenshot-take-snapshot.png)

![Snapshot name and description entered](15-screenshot-snapshot-description.png)

![Snapshot successfully created](16-screenshot-snapshot-complete.png)

If a future exercise changes or damages the VM configuration, the machine can be restored to this baseline.

---

# 🔎 Lab Verification

| ✅ Test                        | 🧾 Command                      | 🎯 Expected Result              |
| ----------------------------- | -------------------------------- | -------------------------------- |
| 🌐 Check IP address           | `ifconfig`                       | Correct Kali IP displayed        |
| 📡 Test Internet connectivity | `ping 8.8.8.8`                   | Successful replies, 0% loss      |
| 🌍 Test web access            | Open Firefox → google.com        | Page loads successfully          |
| 🔄 Verify snapshot            | Restore snapshot and run `ifconfig` | Baseline configuration restored |

### Example Results

```text
IP Address:
10.0.2.2/24

DNS/Internet:
0% packet loss to 8.8.8.8
```

---

# 🐞 Problems Encountered & Solutions

## Problem 1. Interface Not Picking Up Address After Configuration Changes

After editing the IPv4 settings for the wired connection, the interface needed to be reset before changes took effect reliably.

The fix used was to cycle the interface manually:

```bash
sudo ifconfig eth0 down
sudo ifconfig eth0 up
```

Connectivity was confirmed afterward with `ping 8.8.8.8`.

> **Important:** Network interface and connection names may differ between systems. Always confirm your actual interface name (e.g. with `ip a` or `ifconfig`) before running similar commands.

---

## Problem 2. Custom NAT Network Subnet (10.0.0.0/24) Didn't Work

The original plan was to create the NAT Network on a custom subnet, `10.0.0.0/24`, with Kali set to `10.0.0.2` and gateway `10.0.0.1`. After applying this configuration, Kali lost connectivity — it could not reach the gateway or the internet.

**Fix:** Instead of forcing a custom subnet, the NAT Network was left on VirtualBox's default subnet, `10.0.2.0/24`. Kali's IPv4 address and gateway were set to match that same range (`10.0.2.2` with gateway `10.0.2.1`), which resolved the issue and connectivity worked immediately.

> **Takeaway:** When creating a NAT Network in VirtualBox, it's often simpler and more reliable to keep the default auto-assigned subnet rather than manually overriding it, unless there's a specific reason to use a custom range.

---

# 💡 What I Learned

Through this project, I learned how to create and configure a virtual environment for cybersecurity practice.

The most important concepts I learned include:

### 1. NAT vs NAT Network

A standard NAT configuration and a NAT Network serve different purposes. A NAT Network allows multiple VMs connected to the same virtual network to communicate with one another while still providing network address translation for external/internet connectivity — making it useful for a multi-machine cybersecurity lab.

### 2. Virtual Machine Networking

I learned how VirtualBox virtual network adapters connect VMs to different types of networks, and how those settings affect communication between machines.

### 3. IPv4 Configuration & Troubleshooting

I learned how to inspect and configure IPv4 addressing in Kali Linux, and how to reset a network interface (`ifconfig down/up`) to resolve connectivity issues after configuration changes.

### 4. VM Snapshots

I learned that a clean snapshot should be created **before performing risky or experimental activities**, giving a known-good recovery point for future exercises.

### 5. Documentation

I learned that documenting commands, configuration, screenshots, problems, and solutions is an important part of a professional cybersecurity project.

---

# 🔐 Security & Ethical Use

This laboratory is intended strictly for education purposes only.

---

# 🔗 Tools & Resources

- **VirtualBox:** [https://virtualbox.org/wiki/Downloads](https://virtualbox.org/wiki/Downloads)
- **Kali Linux:** [https://kali.org/get-kali](https://kali.org/get-kali)
- **7-Zip:** [https://7-zip.org/download.html](https://7-zip.org/download.html)

---

# 👤 Author

**David Khoury**
Cybersecurity Student

---

## 📌 Project Information

**Program Name:** Cybersecurity Lab Project | **Week:** 01 | **Project:** Cybersecurity & Pentesting Lab Setup | **Repository:** GitHub
