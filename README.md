# Linux Process and Service Management Practice

## Overview
This task focuses on understanding **Linux processes, services, and system monitoring**.
All commands were practiced on a Linux EC2 instance using the terminal.

---

## Topics Practiced

- Viewing running processes
- Understanding process states
- Killing processes using signals
- Managing services using systemctl
- Monitoring system resources

---

## Commands Used and Observations

### List Running Processes

```bash
ps -ef
ps aux
top

## Install servers using
apt-update
yum install -y nginx
-> start the service
 systemctl start nginx
 systemctl enable nginx (as a boot)
 systemctl stop nginx
 systemctl status nginx (status of nginx)

