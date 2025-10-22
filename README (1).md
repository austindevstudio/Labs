# 🌟 AWS EC2 — Windows Instance Lab 🌟
## 🎬 Watch Me Build This Lab!
[(<div>
    <a href="https://www.loom.com/share/fd3e34db172e4994931d20da01240fa3">
      <p>AWS Virtual Machine Lab | 8 October 2025 - Watch Video</p>
    </a>
    <a href="https://www.loom.com/share/fd3e34db172e4994931d20da01240fa3">
      <img style="max-width:300px;" src="https://cdn.loom.com/sessions/thumbnails/fd3e34db172e4994931d20da01240fa3-5e4ae23a538d3181-full-play.gif">
    </a>
  </div>)]
 <div style="position: relative; padding-bottom: 62.5%; height: 0;"><iframe src="https://www.loom.com/embed/fd3e34db172e4994931d20da01240fa3?sid=967fd70d-275a-4a64-8917-9e602bef819a" frameborder="0" webkitallowfullscreen mozallowfullscreen allowfullscreen style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;"></iframe></div>

**Author:** User  
**Date:** October 7, 2025

---

## 🎯 Objective
Spin up a Windows virtual machine (EC2 instance) in AWS and connect via Remote Desktop (RDP) for hands-on practice.

## 🛠 Prerequisites
- AWS account with EC2 & key pair permissions
- Basic knowledge of AWS Management Console
- Windows-capable machine with RDP client installed or ready to download

---

## 🚀 Lab Steps (Step-by-Step)

### 1️⃣ Launch an EC2 Instance
- Open **AWS Management Console** → **EC2**
- Click **Launch instance**
- Add a **Name tag**: `WindowsLab-01`

### 2️⃣ Choose an AMI
- Select a Windows Server AMI:
  - `Microsoft Windows Server 2019 Base`
  - `Microsoft Windows Server 2022 Base`

### 3️⃣ Choose an Instance Type
- Pick instance type based on lab needs (e.g., `t2.micro` for free-tier)

### 4️⃣ Configure Key Pair 🔑
- Select existing key pair or create a new one
- Download & safely store `.pem` file

### 5️⃣ Launch the Instance 🚀
- Click **Launch instance**
- Wait for initialization

### 6️⃣ Access Instance Details
- Click the **Instance ID**
- Confirm **Status Checks** show 2/2 passed

### 7️⃣ Connect via RDP 🖥
- Click **Connect** → **RDP client**
- Click **Download Remote Desktop File** (`.rdp`)

### 8️⃣ Retrieve Windows Password 🔐
- Click **Get Windows Password**
- Upload `.pem` file
- Click **Decrypt Password**
- Copy Administrator username & password

### 9️⃣ Launch Remote Desktop
- Open downloaded `.rdp` file
- Paste credentials
- Confirm connection → Windows desktop loads ✅

---

## 💡 Notes & Tips
- Keep `.pem` key secure 🔑
- RDP issues?
  - Ensure public subnet & IPv4 assigned
  - Security group allows inbound RDP (TCP 3389)
  - Check firewall or VPN restrictions
- Wait a few mins if password button is disabled

## 🛠 Troubleshooting
- **Initialization stuck:** Refresh & wait; check AWS Health Dashboard
- **RDP timeout:** Verify security group & IP
- **Incorrect password:** Re-decrypt with correct `.pem`

## 🔒 Security Reminder
- Use ephemeral credentials
- Consider AWS Systems Manager Session Manager for production access

## 🧹 Clean-up (Recommended)
- Terminate EC2 instance after lab
- Delete unused key pairs & security groups

## ✨ Optional Enhancements
- Add EC2 console screenshots
- Include expected outputs & error messages
- PowerShell commands for advanced tasks

## 📝 Lab Reflection
- **Successes:** Instance launched, RDP connection established
- **Improvements:** Practice Session Manager & IAM roles for secure connections

---

*End of Lab* ✅
