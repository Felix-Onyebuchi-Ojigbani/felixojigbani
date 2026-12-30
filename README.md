![Felix Onyebuchi Ojigbani - Linux System Administrator](banner.png)


<div align="center">

# FELIX ONYEBUCHI OJIGBANI

### Linux | Red Hat System Administration | Infrastructure

**Aspiring Linux / Red Hat System Administrator**

Building practical experience in Linux system administration, server management, virtualisation and web application hosting.

![Linux](https://img.shields.io/badge/Linux-System%20Administration-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Red Hat](https://img.shields.io/badge/Red%20Hat-RHEL%208.10-EE0000?style=for-the-badge&logo=redhat&logoColor=white)
![VMware](https://img.shields.io/badge/VMware-ESXi-607078?style=for-the-badge&logo=vmware&logoColor=white)
![Apache](https://img.shields.io/badge/Apache-Web%20Server-D22128?style=for-the-badge&logo=apache&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.2-777BB4?style=for-the-badge&logo=php&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

</div>

---

## FOOS Global Marketplace

<div align="center">

**A practical Linux server-hosted marketplace project**

<img src="screenshots/foos-homepage.png" alt="FOOS Global Marketplace homepage" width="900">

</div>

## Technical Skills

| Area | Technologies and Skills |
|---|---|
| Operating Systems | Red Hat Enterprise Linux 8.10, Linux |
| Virtualisation | VMware ESXi, VMware Workstation |
| Web Hosting | Apache HTTP Server 2.4 |
| Programming | PHP 8.2 |
| Database | SQLite |
| Security | SSH key authentication, access control, Linux hardening |
| Administration | Users, processes, packages, storage and LVM |
| Tools | PuTTY, WinSCP, Vim, Git |

## Professional Certification

### Google Technical Support Fundamentals
- **Provider:** Google
- **Platform:** Coursera
- **Completion date:** 6 September 2025
- **Type:** Online course
- **Certificate:** [View Google Technical Support Fundamentals Certificate](certificates/google-technical-support-fundamentals.pdf)

## Linux & Red Hat Training

Practical learning and exercises covering:

1. Introduction to Linux – Part 1
2. Introduction to Linux – Part 2
3. Deploying Virtual Machines on VMware ESXi
4. Deploying Virtual Machines on VMware Workstation
5. Files and Directories – Part 1
6. Files and Directories – Part 2
7. The VI Editor
8. Linux Directory Structure
9. User Account Management – Part 1
10. User Account Management – Part 2
11. Package Management – Part 1
12. Package Management – Part 2
13. Resetting the Root Password
14. SSH Key-Based Authentication
15. Storage Management – Part 1
16. Storage Management – Part 2 (LVM)
17. Storage Management – Part 3 (LVM)
18. Process Management – Part 1
19. Process Management – Part 2
20. Apache Web Server
21. Linux Security and Hardening

## Practical Project – FOOS Global Marketplace

I am building and maintaining **FOOS Global Marketplace**, a web-based marketplace hosted on a Red Hat Enterprise Linux server.

**Infrastructure and technologies:**

- Red Hat Enterprise Linux 8.10
- Apache HTTP Server 2.4
- PHP 8.2
- SQLite
- VMware ESXi
- PHPMailer

**Practical implementation:**

- Linux server configuration and administration
- Apache web server deployment
- PHP application hosting
- SQLite database management
- User authentication and access control
- Product and service management
- Order processing and inventory management
- Email configuration and troubleshooting
- Application security and maintenance

**Project repository:** [FOOS Global Marketplace](https://github.com/Felix-Onyebuchi-Ojigbani/foos-global-marketplace)

---

## Hands-on Linux System Administration

Practical administration experience using Red Hat Enterprise Linux 8.10.

### Projects and Practical Skills

- RHEL 8.10 server administration.
- Apache HTTP Server configuration and management.
- PHP 8.2 and PHP-FPM service management.
- SQLite database administration.
- SELinux security contexts and file permissions.
- SSH access and authentication.
- PHPMailer email configuration and troubleshooting.
- Git version control and GitHub deployment.
- Linux service management and troubleshooting.
- Web application hosting and maintenance.

### Linux Administration Commands

- `systemctl status httpd`
- `systemctl status php-fpm`
- `getenforce`
- `ls -Z /var/www/foos/public`
- `git status`

These projects demonstrate practical experience in Linux administration, server management, web hosting, security and application deployment.

---

## Professional Development Goals

- Advance my Red Hat Linux administration skills.
- Develop expertise in Linux server security and hardening.
- Improve infrastructure and virtualisation management.
- Gain deeper knowledge of networking and cloud technologies.
- Develop practical experience in DevOps and automation.

## Current Focus

Building practical Linux administration experience, improving server security and developing reliable production-ready infrastructure.

---

<div align="center">

**Thank you for visiting my GitHub portfolio!**

</div>
---

## Advanced RHEL 8.10 – Hands-on System Administration

### 1. RPM and DNF Package Management

- Inspected Apache package information using `rpm -qi`.
- Examined package dependencies using `rpm -qR`.
- Listed installed package files using `rpm -ql`.
- Verified Apache package integrity using `rpm -V httpd`.
- Checked package consistency using `dnf check`.
- Checked available updates using `dnf check-update`.

### 2. Linux Kernel Security Updates

- Identified installed and running kernel versions.
- Inspected the default boot kernel using `grubby`.
- Applied a kernel security update.
- Rebooted the RHEL server.
- Verified the running kernel using `uname -r`.

### 3. Service Management and Recovery

- Investigated Apache service status after reboot.
- Started Apache using `systemctl start httpd`.
- Enabled automatic startup using `systemctl enable httpd`.
- Verified Apache and PHP-FPM were active and enabled.

### 4. Firewall and Network Administration

- Inspected firewalld configuration using `firewall-cmd`.
- Reviewed permitted services and network ports.
- Inspected listening ports using `ss -tulnp`.
- Confirmed Apache was listening on HTTP port 80.

### 5. Apache Troubleshooting

- Inspected Apache error logs.
- Tested the local web server using `curl -I http://localhost`.
- Received HTTP 200 OK.
- Verified the FOOS homepage through a web browser.

### Practical Commands

```bash
rpm -qi httpd
rpm -qR httpd
rpm -ql httpd
rpm -V httpd
dnf check
dnf check-update
uname -r
grubby --default-kernel
systemctl enable httpd
systemctl is-active httpd php-fpm
firewall-cmd --list-all
ss -tulnp
curl -I http://localhost
```
---

## RHEL 8.10 – Practical System Administration Evidence

These screenshots demonstrate hands-on Linux system administration on Red Hat Enterprise Linux 8.10.

### 1. RHEL Server and Kernel
![RHEL Server](screenshots/linux-admin/01-rhel-server-kernel.png.jpeg)

### 2. RPM Package Verification
![RPM Verification](screenshots/linux-admin/02-rpm-verification.png.jpeg)

### 3. Apache and PHP-FPM Services
![Service Status](screenshots/linux-admin/03-services-status.png.jpeg)

### 4. Firewall Configuration
![Firewall Status](screenshots/linux-admin/04-firewall-status.png.jpeg)


### 5. FOOS Website HTTP Verification

 ![HTTP Check](screenshots/linux-admin/05-foos-http-check.png.jpeg)
---

## Linux System Administration – Practical Evidence

Screenshots demonstrating practical administration tasks completed on Red Hat Enterprise Linux 8.10.

### 01. RHEL Server and Kernel
![RHEL Server](screenshots/linux-admin/01-rhel-server-kernel.png.jpeg)

### 02. RPM Package Verification
![RPM Verification](screenshots/linux-admin/02-rpm-verification.png.jpeg)

### 03. Linux Services Management
![Services](screenshots/linux-admin/03-services-status.png.jpeg)

### 04. Firewall Administration
![Firewall](screenshots/linux-admin/04-firewall-status.png.jpeg)

### 05. FOOS Apache HTTP Server
![FOOS HTTP](screenshots/linux-admin/05-foos-http-check.png.jpeg)

### 06. User and Group Management
![Users and Groups](screenshots/linux-admin/06-user-group-management.png.jpeg)

### 07. Linux File Permissions
![Permissions](screenshots/linux-admin/07-linux-file-permissions.png.jpeg)

### 08. SELinux Administration
![SELinux](screenshots/linux-admin/08-selinux-administration.png.jpeg)

### 09. LVM Storage Management
![LVM](screenshots/linux-admin/09-lvm-storage-management.png.jpeg)
