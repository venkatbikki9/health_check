# System Health Check

## Author
Venkat  
Date: September 10, 2025

## Description
This is a Bash script to perform a basic system health check. It collects and logs important system metrics such as uptime, CPU usage, memory usage, disk space, top memory-consuming processes, and status of key services nginx, ssh.

The output is appended to a log file named healthlog.txt.

## Features

- Logs current system date and time  
- Shows system uptime  
- Shows CPU load averages  
- Shows memory usage in MB  
- Checks disk space usage  
- Lists top 5 memory-consuming processes  
- Verifies status of critical services: nginx, ssh


## Commands
1. touch healthcheck.sh     = to create the sh file
2. vi healthcheck.sh        = to write inside the file
3. chmod 777 healthcheck.sh = to change the permissions
4. ./healthcheck.sh         = executes the file
5. cat healthlog.txt        = checks the content of the file.


