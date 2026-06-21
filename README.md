# 🖥️ aws-ec2-apache-web-server
### Project 2 — The Server Commander | Cloud Computing

---

## 📋 Project Requirement

**Scenario:** A startup needed a dedicated server environment to launch a new dynamic application. They required full control over the Operating System (OS) to install custom software and apply security patches.

**Mission:**
- Act as a **SysAdmin** and provision a virtual server in the cloud
- Launch a **Virtual Machine (EC2)** using Linux (Ubuntu)
- Connect to the server securely using **SSH**
- Install a **Web Server (Apache)** via the command line
- Host a custom **"Welcome to DecodeLabs"** webpage on the server

**Tools:** AWS EC2 / Terminal

---

## ✅ What I Did

### 1. Launched an EC2 Instance
- Launched a **t3.micro** Ubuntu instance on AWS EC2 named **`DecodeLabs-Project2`** in the **Europe (Stockholm) eu-north-1** region
- Instance ID: `i-0e76082550090c90e`
- Public IPv4: `13.60.11.188`
- Private IPv4: `172.31.24.185`
- Public DNS: `ec2-13-60-11-188.eu-north-1.compute.amazonaws.com`

### 2. Connected via SSH
Connected securely to the EC2 instance using an SSH key pair:

```bash
ssh -i project_2-key.pem ubuntu@13.60.11.188
```

Successfully logged into **Ubuntu 26.04 LTS (GNU/Linux 7.0.0-1004-aws x86_64)**.

### 3. Updated the System
Ran system update and upgrade to ensure the latest packages and security patches:

```bash
sudo apt update
sudo apt upgrade -y
```

### 4. Installed Apache Web Server
Installed Apache2 and started the service:

```bash
sudo apt install apache2 -y
sudo systemctl start apache2
sudo systemctl enable apache2
```

Verified Apache was **active (running)**:
```
● apache2.service - The Apache HTTP Server
   Loaded: loaded (/usr/lib/systemd/system/apache2.service; enabled; preset: enabled)
   Active: active (running) since Wed 2026-05-27 12:14:49 UTC
   Main PID: 12250 (apache2)
```

### 5. Hosted Custom "Welcome to DecodeLabs" Webpage
Replaced the default Apache page with a custom HTML file:

```bash
sudo tee /var/www/html/index.html > /dev/null << 'EOF'
<!DOCTYPE html>
<html>
<head>
    <title>DecodeLabs Project 2</title>
</head>
<body>
    <h1>Welcome to DecodeLabs</h1>
    <h2>Cloud Computing Project 2</h2>
    <p>Hosted on AWS EC2 using Apache Web Server.</p>
</body>
</html>
EOF
```

### 6. Outcome
The webpage is live and accessible at:
```
http://13.60.11.188
```

The browser displays **"Welcome to DecodeLabs — Cloud Computing Project 2 — Hosted on AWS EC2 using Apache Web Server."**

---

## 🛠️ Tech Stack
- **Cloud Provider:** AWS
- **Service:** Amazon EC2 (Elastic Compute Cloud)
- **Instance Type:** t3.micro
- **OS:** Ubuntu 26.04 LTS
- **Web Server:** Apache2
- **Region:** Europe (Stockholm) — eu-north-1
- **Access:** SSH with PEM key pair
