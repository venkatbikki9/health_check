# System Health Check Script

## Author
Venkat  
**Date**: September 10, 2025

## Description
This is a Bash script to perform a basic system health check. It collects and logs important system metrics such as uptime, CPU usage, memory usage, disk space, top memory-consuming processes, and status of key services (`nginx`, `ssh`).

The output is appended to a log file named `healthlog.txt`.

---

## Features

- Logs current system date and time  
- Shows system uptime  
- Displays CPU load averages  
- Reports memory usage in MB  
- Checks disk space usage  
- Lists top 5 memory-consuming processes  
- Verifies status of critical services: `nginx`, `ssh`

---

## Usage

### Step 1: Make the script executable

```bash
chmod +x healthcheck.sh
