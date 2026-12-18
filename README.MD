Linux Fundamentals
A hands-on Linux learning project focused on IT Support and System Administration.
Lab Environment
- Ubuntu Server
- Oracle VirtualBox
- PuTTY (SSH)
- Windows host machine
- Git and GitHub
Module 1: Linux Basics and File Management
Commands Practiced
Command	Purpose
pwd	Display current directory
ls	List files and directories
ls -l	Display detailed file information
mkdir	Create a directory
cd	Change directory
touch	Create an empty file
echo	Display text
cat	Display file contents
>	Redirect output and overwrite a file
>>	Append output to a file
cp	Copy files
mv	Move or rename files
rm -i	Delete files with confirmation

Practical Exercise
mkdir Module-test
cd Module-test
pwd
touch employee.txt
echo "shashank" > employee.txt
echo "IT Support Specialist" >> employee.txt
cat employee.txt
cp employee.txt backup.txt
mv backup.txt employee-backup.txt
rm -i employee-backup.txt
ls -l


Additional Skills Practiced
- Linux disk and memory monitoring
- SSH remote access using PuTTY
- NAT port forwarding in VirtualBox
- Git repository initialization
- Git commits and GitHub pushes
- Troubleshooting GitHub authentication and permissions
Learning Progress
Module 1: Linux Basics and File Management

Module 2: Users, Groups and File Permissions

Author: Shashank GR


---

## Module 2: Linux Users, Groups and File Permissions

### Objective
Learn Linux user administration, group management,
file permissions, ownership and employee offboarding.

### 1. User Management

| Command | Purpose |
|---|---|
| whoami | Check current username |
| id | Display UID, GID and groups |
| groups | Display group memberships |
| cat /etc/passwd | List local user accounts |
| grep '^shashank:' /etc/passwd | Find a specific user |
| sudo adduser employee1 | Create a new user |
| id employee1 | Verify user creation |
| su - employee1 | Switch to another user |
| exit | Return to the original user |

### 2. Group Management

- Created an IT support group.
- Added employee1 to the group.
- Verified group membership.

Commands:

    sudo groupadd it-support
    sudo usermod -aG it-support employee1
    id employee1

### 3. File Permissions

| Permission | Meaning | Value |
|---|---|---|
| r | Read | 4 |
| w | Write | 2 |
| x | Execute | 1 |
| - | No permission | 0 |

| Numeric Permission | Owner | Group | Others |
|---|---|---|---|
| 600 | rw- | --- | --- |
| 640 | rw- | r-- | --- |
| 660 | rw- | rw- | --- |
| 644 | rw- | r-- | r-- |
| 755 | rwx | r-x | r-x |

Commands practiced:

    touch confedential.txt
    ls -l confedential.txt
    chmod 600 confedential.txt
    chmod 640 confedential.txt
    chmod g+w confedential.txt
    chmod g-w confedential.txt

### 4. File Ownership

Change group ownership:

    chgrp it-support confedential.txt

Change user ownership:

    sudo chown shashank /home/employee1/confedential.txt

Verify ownership:

    sudo ls -l /home/employee1/confedential.txt

### 5. Employee Offboarding

Lock password authentication:

    sudo passwd -l employee1

Verify password status:

    sudo passwd -S employee1

Status indicators:

- L: Password locked
- P: Usable password
- NP: No password

Password locking does not necessarily block
SSH key authentication or existing sessions.

### Practical Achievements

- Successfully created a Linux user.
- Created and managed a security group.
- Configured numeric and symbolic permissions.
- Modified file and group ownership.
- Troubleshot insufficient sudo privileges.
- Simulated employee onboarding and offboarding.
- Verified password locking.

### Module Status

Completed: December 18, 2026


## Module 3 - Linux Package Management

### Objective
Understand how to manage software packages using APT in Ubuntu.

### Commands Practiced

| Command | Purpose |
|---|---|
| cat /etc/os-release | Check OS information |
| sudo apt update | Refresh package lists |
| apt list --upgradable | List available upgrades |
| apt upgrade --simulate | Preview upgrades |
| apt search htop | Search for a package |
| apt policy tree | Check package status and version |
| sudo apt install tree | Install a package |
| tree --version | Check software version |
| tree | Display directory hierarchy |
| sudo apt remove tree | Uninstall a package |

### Additional Concepts
- apt upgrade: Upgrade installed packages.
- apt remove: Remove software while retaining configuration files.
- apt purge: Remove software and its system configuration files.
- apt autoremove: Remove unnecessary dependencies.

### Practical Results
- Previewed 67 package upgrades without applying them.
- Identified htop as an already installed package.
- Installed tree version 2.3.1-1.
- Successfully tested the tree command.
- Uninstalled tree and verified its removal.

### Status
Module 3 completed successfully.



---

## Module 4 - Linux Process and Service Management

### Objective

Learn how to monitor Linux processes, identify resource
utilization and manage system services using systemctl.

### 1. View Running Processes

Command:

```bash
ps aux
```

This command displays running processes, including their
PID, CPU usage, memory usage and associated users.

Processes identified:

| Process | PID | Purpose |
|---|---|---|
| systemd | 1 | System and service management |
| cron | 1005 | Scheduled task execution |
| sshd | 1447 | Remote SSH connections |
| bash | 1503 | Command-line shell |
| snapd | 3270 | Snap package management |

### 2. Real-Time Process Monitoring

Command:

```bash
top
```

Observed the following parameters:

- PID: Process Identification Number
- %CPU: CPU utilization
- %MEM: Memory utilization
- TIME+: Total CPU time consumed
- COMMAND: Process or program name

Pressed q to exit the monitoring screen.

### 3. Check Service Status

```bash
systemctl status cron
```

Result: Active (running)

### 4. Restart a Service

```bash
sudo systemctl restart cron
```

Verified the service using:

```bash
systemctl status cron --no-pager
```

Result:

- Previous PID: 1005
- New PID: 4654
- Status: Active (running)

The cron service restarted successfully.

### 5. Stop a Service

```bash
sudo systemctl stop cron
```

Verified using:

```bash
systemctl status cron --no-pager
```

Result: Inactive (dead)

The cron service stopped successfully.

### 6. Start a Service

```bash
sudo systemctl start cron
```

Result: Active (running)

The cron service was restored successfully.

### Real-World Applications

- Troubleshooting high CPU and memory utilization.
- Identifying running applications and processes.
- Restarting services during troubleshooting.
- Verifying service availability.
- Managing background services on Linux servers.

### Skills Acquired

- Linux process monitoring
- CPU and memory utilization monitoring
- Process identification
- Systemctl service management
- Service status verification
- Starting, stopping and restarting services

### Practical Status

Process monitoring and basic service management completed.

Pending practice:
- Process termination using kill
- Service logs using journalctl


cat >> README.MD <<'EOF'

### Safe Process Termination

Created a temporary background process:

```bash
sleep 600 &
```

Identified and verified the process (PID 5130):

```bash
ps -p 5130 -o pid,user,stat,cmd
```

Terminated the process using SIGTERM:

```bash
kill 5130
```

Verified successful termination:

```bash
ps -p 5130
```

Result: The test process was successfully terminated.

### Service Log Analysis

Viewed the latest 20 cron service log entries:

```bash
sudo journalctl -u cron -n 20 --no-pager
```

Observations:
- Cron restarted successfully with PID 4654.
- Cron stopped successfully.
- Cron started again with PID 4751.
- The EXTRA_OPTS warning did not prevent startup.
- Learned to analyze service history and troubleshoot service issues.

### Module 4 Status: Completed

EOF

cat >> README.MD <<'EOF'

---

## Module 5 - Linux Networking Fundamentals

**Date:** 19 December 2026
**Environment:** Ubuntu Server

### Objective

Understand Linux networking, IP addressing, DNS,
network connectivity, ports and troubleshooting.

### Practical Exercises

| Command | Purpose | Result |
|---|---|---|
| `ip addr show` | Identify IP addresses | 10.0.2.15/24 |
| `ip route` | Identify default gateway | 10.0.2.2 |
| `ping -c 4 10.0.2.2` | Test gateway connectivity | 0% packet loss |
| `ping -c 4 8.8.8.8` | Test external connectivity | 0% packet loss |
| `ping -c 4 google.com` | Test DNS and connectivity | 0% packet loss |
| `resolvectl status` | Identify DNS servers | 172.20.10.1 |
| `sudo ss -tulnp` | Check listening ports | SSH and DNS verified |
| `sudo ss -tnp state established` | Check active connections | SSH session verified |
| `ip -s link show enp0s3` | Check interface statistics | Zero errors and drops |
| `curl -I --max-time 15 https://www.google.com` | Test HTTPS connectivity | HTTP/2 200 |

### Key Concepts Learned

- IPv4 addressing and subnet masks
- Loopback addresses and default gateways
- DNS resolution
- TCP and UDP ports
- Listening and established connections
- Network interface statistics
- HTTP and HTTPS connectivity

### Real-World Troubleshooting Approach

1. Verify the network interface and IP address.
2. Check the default gateway.
3. Test gateway connectivity.
4. Test external IP connectivity.
5. Verify DNS resolution.
6. Check service ports and active connections.
7. Examine network errors and dropped packets.
8. Verify application-level connectivity.

### Outcome

Successfully performed all 10 networking exercises
and verified basic Linux network connectivity.

**Module Status: Completed**

EOF

