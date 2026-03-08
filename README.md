````md
*This project has been created as part of the 42 curriculum by kkumar.*

# Born2beRoot

## Overview

Born2beRoot is a system administration project from the 42 curriculum.  
The objective is to create and configure a **secure Linux server** inside a virtual machine while following strict security rules.

The project focuses on understanding:

- Linux server setup
- System security
- Disk management
- User and permission management
- Network configuration
- Monitoring and automation

The server runs a **minimal Linux installation** without a graphical interface and must follow strict configuration requirements.

---

#  Project Goals

This project aims to teach:

| Skill | Description |
|------|-------------|
| Linux Administration | Install and configure a secure Linux system |
| Security | Apply password policies and firewall rules |
| Virtualization | Work with virtual machines |
| Storage Management | Configure encrypted partitions using LVM |
| Automation | Create monitoring scripts |

---

#  Virtualization

The project must be executed inside a virtual machine.

### VirtualBox vs UTM

| Feature | VirtualBox | UTM |
|--------|-------------|-----|
| Platform | Cross-platform | Mostly macOS |
| Ease of Use | Very easy | Easy |
| Performance | Good | Good |
| Recommended | Yes | Optional (macOS users) |

For this project **VirtualBox** was used.

---

#  Operating System Choice

Two distributions were allowed:

| Distribution | Description |
|--------------|-------------|
| Debian | Community-based Linux distribution |
| Rocky Linux | Enterprise Linux based on Red Hat |

### Why Debian?

Debian was chosen because it is:

- Stable
- Well documented
- Beginner-friendly
- Lightweight

### Debian vs Rocky Linux

| Feature | Debian | Rocky Linux |
|--------|--------|-------------|
| Package Manager | `apt` / `dpkg` | `dnf` / `rpm` |
| Target Users | General purpose | Enterprise servers |
| Security System | AppArmor | SELinux |
| Learning Curve | Easier | More complex |

---

#  Security Systems

### AppArmor vs SELinux

| Feature | AppArmor | SELinux |
|-------|-----------|---------|
| Configuration | Simple | Complex |
| Policy System | Profile based | Label based |
| Default Distribution | Debian | Rocky Linux |
| Learning Curve | Beginner friendly | Advanced |

Since Debian is used, **AppArmor** is enabled.

---

#  Firewall Configuration

### UFW vs firewalld

| Feature | UFW | firewalld |
|------|------|-----------|
| Default in | Debian / Ubuntu | Rocky / RedHat |
| Interface | Simple CLI | Zone-based |
| Complexity | Low | Medium |

For Debian the firewall **UFW** is used.

### Firewall Rules

| Port | Status | Purpose |
|----|------|------|
| 4242 |  Open | SSH access |
| Others |  Closed | Security |

Firewall is enabled at system startup.

---

#  Disk Partitioning

The system uses **LVM (Logical Volume Manager)** with encrypted partitions.

### Example Layout

| Mount Point | Purpose |
|-------------|---------|
| `/boot` | Boot files |
| `/` | Root filesystem |
| `/home` | User data |
| `/var` | Logs and variable files |
| `/srv` | Server data |
| `/tmp` | Temporary files |

### Why LVM?

- Flexible storage management
- Partitions can be resized
- Better disk management

---

#  User Management

Two main users exist in the system.

| User | Role |
|-----|------|
| `root` | System administrator |
| `<login>` | Main user account |

### Groups

| Group | Purpose |
|------|--------|
| `sudo` | Administrative privileges |
| `user42` | Project requirement |

The main user belongs to **both groups**.

---

#  Password Policy

Strong password policies were implemented.

| Rule | Value |
|----|------|
| Password expiration | 30 days |
| Minimum days between changes | 2 |
| Expiration warning | 7 days |
| Minimum length | 10 characters |
| Character requirements | Uppercase, lowercase, number |
| Username in password | Not allowed |
| Consecutive identical characters | Max 3 |

After configuring these rules, **all passwords were updated**.

---

#  SSH Configuration

Secure SSH access is configured.

| Setting | Value |
|-------|------|
| Port | `4242` |
| Root login | Disabled |
| Authentication | Password |

### Example Connection

```bash
ssh <username>@localhost -p 4242
````

---

# ⚙️ Sudo Configuration

The sudo system was configured with strict security rules.

| Rule                 | Description         |
| -------------------- | ------------------- |
| Password attempts    | Maximum 3           |
| Custom error message | Enabled             |
| Logging              | All commands logged |
| TTY required         | Enabled             |
| Secure paths         | Restricted          |

### Log Directory

```
/var/log/sudo/
```

---

#  Monitoring Script

A monitoring script named:

```
monitoring.sh
```

was created in **Bash**.

### Execution

The script runs:

* At **system startup**
* Every **10 minutes**

using **cron** and broadcasts information using `wall`.

### Information Displayed

| Information  | Description                      |
| ------------ | -------------------------------- |
| Architecture | OS and kernel version            |
| CPU          | Physical and virtual processors  |
| Memory       | RAM usage                        |
| Storage      | Disk usage                       |
| CPU Load     | Current usage percentage         |
| Last Boot    | Last system restart              |
| LVM          | Whether LVM is active            |
| Connections  | Active TCP connections           |
| Users        | Logged-in users                  |
| Network      | IP and MAC address               |
| Sudo         | Number of sudo commands executed |

---

#  Instructions

### Clone the repository

```bash
git clone <repository_url>
```

###  Start the Virtual Machine

Open the VM using **VirtualBox**.

###  Connect using SSH

```bash
ssh <username>@localhost -p 4242
```

---

# Resources

Useful documentation:

| Resource                    | Link                                                       |
| --------------------------- | ---------------------------------------------------------- |
| Debian Documentation        | [https://www.debian.org/doc/](https://www.debian.org/doc/) |
| Debian Wiki                 | [https://wiki.debian.org](https://wiki.debian.org)         |
| Linux Documentation Project | [https://tldp.org](https://tldp.org)                       |
| Linux Commands              | [https://linux.die.net](https://linux.die.net)             |

---

# Use of AI

AI tools were used for:

* Learning Linux system administration concepts
* Understanding configuration examples for:

  * LVM
  * SSH
  * UFW
  * Password policies
* Structuring the documentation

All configurations were implemented and tested manually in the virtual machine.

---

# What I Learned

Through this project I gained experience in:

* Linux system setup
* Server security
* Disk management with LVM
* Firewall configuration
* SSH server management
* Automation using Bash and cron