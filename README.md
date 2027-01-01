#  Samia Zahid — AWS Portfolio Website

![License: MIT](https://img.shields.io/badge/License-MIT-1f6feb?style=flat-square)

> **Live Site:** [http://16.170.236.11](http://16.170.236.11)

A personal portfolio website built as part of the **Linux Fundamentals** course at the **University of Lahore** — showcasing projects, skills, certifications, and a full AWS EC2 deployment walkthrough.

---

##  About

| Field | Details |
|-------|---------|
| **Name** | Samia Zahid |
| **SAP ID** | 70177711 |
| **Program** | BS Robotics & Artificial Intelligence |
| **Section** | Section B |
| **University** | University of Lahore |
| **Course** | Linux Fundamentals |

---

##  File Structure

```
portfolio/
│
├── samia-portfolio.html   # Main portfolio — all HTML + CSS + JS in one file
├── 20315.jpg              # Project image: US Mortality AI Dashboard
├── 20316.jpg              # Project image: Word Guessing Game
├── 20317.jpg              # Project image: AI Voice Assistant
├── 20318.jpg              # Project image: Personal Portfolio Website
├── 20319.jpg              # Project image: Student Mental Health Survival Kit
└── README.md              # This file
```

>  **Important:** All `.jpg` files must be in the **same folder** as `samia-portfolio.html` — otherwise project images will not load.

---

## 🚀 How to Deploy on AWS EC2

This portfolio is hosted on an **AWS EC2 Ubuntu instance** using **Apache2**. Here's how it was deployed:

### Step 1 — Launch EC2 Instance
- AMI: Ubuntu Server 22.04 LTS
- Instance Type: t2.micro (Free Tier)
- Security Group: Allow Port 22 (SSH) + Port 80 (HTTP)
- Generate a `.pem` key pair for SSH access

### Step 2 — Connect via SSH
```bash
chmod 400 your-key.pem
ssh -i "your-key.pem" ubuntu@<your-public-ip>
```

### Step 3 — Update the System
```bash
sudo apt update
sudo apt upgrade -y
```

### Step 4 — Install Apache2
```bash
sudo apt install apache2 -y
sudo systemctl enable apache2
sudo systemctl start apache2
```

### Step 5 — Deploy Portfolio Files
```bash
cd /var/www/html/
sudo rm index.html
sudo nano index.html        # paste portfolio HTML here
# Upload all .jpg files to the same directory
sudo chown -R www-data:www-data /var/www/html/
```

### Step 6 — Configure UFW Firewall
```bash
sudo ufw allow 22
sudo ufw allow 80
sudo ufw enable
sudo ufw status verbose
```

###  Done — Portfolio is Live!
Visit `http://<your-ec2-public-ip>/` in any browser.

---

##  Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | HTML5, CSS3, Vanilla JS |
| Fonts | Space Grotesk, Space Mono (Google Fonts) |
| Hosting | AWS EC2 (Ubuntu 22.04 LTS) |
| Web Server | Apache2 |
| Firewall | UFW |
| Access | SSH Key-Based Authentication |

---

##  Sections Included

- **Hero** — Name, role, student ID card
- **About** — Bio + terminal-style info card
- **Skills** — 6 skill categories + animated progress bars
- **Education** — Timeline (Matric → FSc → BS)
- **Projects** — 8 projects with images and tech labels
- **Certifications** — 5 blockchain-verified certificates
- **Cloud** — Step-by-step AWS deployment walkthrough
- **Contact** — Email links + contact form

---

##  Contact

-  Personal: samiaazahid01@gmail.com
-  Academic: 70177711@student.uol.edu.pk
-  LinkedIn: [samia-zahid-92714436a](https://www.linkedin.com/in/samia-zahid-92714436a)
- 🌐 Live Portfolio: [http://16.170.236.11](http://16.170.236.11)

---

*Deployed as part of Linux Fundamentals coursework — University of Lahore, 2026*
