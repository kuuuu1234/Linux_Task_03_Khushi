# Linux Task 03 – Process Management, System Monitoring & Shell Scripting

---

# Project Overview

Linux is one of the most widely used operating systems in cybersecurity, cloud computing, DevOps, and system administration. Understanding how Linux manages processes, monitors system resources, controls background services, and automates repetitive tasks is an essential skill for every cybersecurity professional.

This project demonstrates the practical use of Linux commands related to process monitoring, process management, system monitoring, service management, security monitoring, and shell scripting. Each command was executed in a Linux environment and the outputs were verified using terminal screenshots.

---

# Objective

The objectives of this task are:

* To understand how Linux manages running processes.
* To learn different commands used for monitoring CPU and memory usage.
* To create, identify, and terminate processes safely.
* To monitor system resources such as RAM, disk space, and uptime.
* To understand Linux services and their importance.
* To automate repetitive tasks using Shell Scripting.
* To use security-related monitoring commands for analyzing system activity.
* To gain practical knowledge useful in system administration and cybersecurity.

---

# Part A – Process Monitoring

Linux treats every running application or program as a **process**. Every process is assigned a unique **Process ID (PID)** that allows the operating system to manage it efficiently.

During this section, the following commands were executed:

# Commands Used

```bash
ps
ps aux
top
htop
```

# Purpose of Commands

* ps displays the currently running processes for the logged-in user.
* ps aux displays detailed information about every running process in the system.
* top provides a real-time view of CPU usage, memory consumption, running processes, and system load.
* htop is an interactive version of top that provides an easier interface for monitoring and managing processes.


![Process Monitoring](PartA.png)

![Process Monitoring](PartA_1.png)

![Process Monitoring](PartA_2.png)

![Process Monitoring](PartA_3.png)

![Process Monitoring](PartA_4.png)

![Process Monitoring](PartA_5.png)

![Process Monitoring](PartA_6.png)

![Process Monitoring](PartA_01.png)

![Process Monitoring](PartA_02.png)

# Observations

* Multiple background and foreground processes were visible.
* Every process was assigned a unique Process ID (PID).
* CPU utilization and memory consumption changed dynamically.
* The `top` command refreshed the process list in real time.
* The `htop` command provided an interactive interface for monitoring running processes.
* Process monitoring is useful for identifying resource-intensive applications and detecting suspicious activities.

---

# Part B – Process Management

Process management involves creating, monitoring, stopping, and controlling processes running on the Linux system.

A temporary process was created using the `sleep` command.

# Commands Used

```bash
sleep 300
```

The process was identified using:

```bash
ps aux | grep sleep
```

The process was terminated using:

```bash
kill PID
kill -9 PID
```


![Process Management](PartB.png)

# Observations

* The `sleep` command created a background process that remained idle for 300 seconds.
* The process was successfully located using the `grep` command.
* The PID obtained from the process list was used with the `kill` command.
* The normal `kill` command sends a termination signal to the process.
* The `kill -9` command forcefully terminates a process that does not respond to normal termination requests.
* Proper process management helps improve system stability and performance.

---

# Part C – System Monitoring

System monitoring allows administrators to continuously monitor hardware resource utilization and overall system health.

# Commands Used

```bash
free -h
df -h
uptime
uname -a
```

# Purpose

* free -h displays RAM and swap memory usage in human-readable format.
* df -h displays disk usage for all mounted partitions.
* uptime displays how long the system has been running along with load averages.
* uname -a displays complete kernel and operating system information.


![System Monitoring](PartC.png)

# Observations

* Available and used memory were successfully displayed.
* Disk utilization for each mounted partition was visible.
* System uptime confirmed that the operating system had been running continuously.
* Kernel version and system architecture information were successfully retrieved.
* These commands are commonly used during troubleshooting and performance analysis.

---

# Part D – Service Monitoring

Linux services are background programs responsible for providing important system functionality.

# Commands Used

```bash
systemctl status ssh
systemctl status NetworkManager
```


![Service Monitoring](PartD.png)

# Observations

* Service status displayed whether the services were active, inactive, or failed.
* Information such as service PID, execution time, and logs were displayed.
* Services automatically start and stop based on system configuration.
* Monitoring services helps administrators quickly identify system issues.
* Essential services like SSH and NetworkManager are critical for remote access and networking.

---

# Part E – Shell Scripting

Shell scripting is used to automate repetitive administrative tasks.

A shell script named system_report.sh was created to generate a simple system report.

# Script Features

The script displays:

* Current Username
* Hostname
* Current Date and Time
* Present Working Directory
* Memory Usage
* Disk Usage

# Script Execution

```bash
chmod +x system_report.sh
./system_report.sh
```


![Shell Script](PartE.png)

![Script Execution](PartE_1.png)

![Output](Output.png)

![Output](output_1.png)

# Observations

* Execution permission was successfully assigned using `chmod +x`.
* The script executed without errors.
* System information was displayed automatically.
* Shell scripting significantly reduces manual administrative work.
* Scripts can be reused and modified for more advanced automation tasks.

---

# Part F – Security Monitoring Commands

The following Linux commands are commonly used during security investigations and system monitoring.

| Command   | Purpose                             | Security Importance                   |
| --------- | ----------------------------------- | ------------------------------------- |
| `netstat` | Displays active network connections | Detect suspicious network connections |
| `ss`      | Displays socket statistics          | Monitor active TCP/UDP sessions       |
| `who`     | Shows logged-in users               | Identify active users on the system   |
| `w`       | Displays user activity              | Monitor user sessions and workload    |
| `last`    | Shows login history                 | Detect unauthorized login attempts    |

# Summary

These commands help security analysts monitor system activity, investigate suspicious behavior, identify unauthorized access, and analyze user sessions during incident response.

---

# Part G – Mini SOC Activity

In this activity, Linux monitoring tools were used to simulate a basic Security Operations Center (SOC) investigation.

# Activities Performed

* Monitored system processes using `top`.
* Reviewed complete process information using `ps aux`.
* Identified processes consuming high CPU and memory.
* Checked process names and associated users.
* Verified the PID before terminating any process.
* Ensured that only unnecessary processes were terminated.

---

