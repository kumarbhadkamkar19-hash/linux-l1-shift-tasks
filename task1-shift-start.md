# Task 1: Shift Start & Ticket Workspace Setup

## Scenario
Logged into a production server for my shift. Recorded the exact time, checked the current folder contents and created a workspace for Ticket #INC1001.

## Commands
```
date
ls
mkdir inc1001_ops
ls
cd inc1001_ops
touch shift_log.txt
ls
```

## Output
```
ubuntu@server:~$ date
Thu Dec 24 05:05:29 UTC 2026
ubuntu@server:~$ ls
lab  newlogfile
ubuntu@server:~$ mkdir inc1001_ops
ubuntu@server:~$ ls
inc1001_ops  lab  newlogfile
ubuntu@server:~$ cd inc1001_ops
ubuntu@server:~/inc1001_ops$ touch shift_log.txt
ubuntu@server:~/inc1001_ops$ ls
shift_log.txt
```

## What I learned
- `date` shows server time (UTC on AWS EC2, IST is 5 hours 30 minutes ahead)
- `mkdir` creates the ticket workspace folder
- `touch` creates an empty file
