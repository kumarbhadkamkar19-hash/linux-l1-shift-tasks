# Task 3: Pre-Change Backup & Permission Audit

## Scenario
Before modifying shift_log.txt, created backup copies, verified the files, checked permissions and sizes with `ls -l`, and confirmed the backup content.

## Commands
```
cp shift_log.txt shift_log_backup.txt
ls
cat shift_log.txt
cat shift_log_backup.txt
ls -l
cp shift_log.txt shift_log.bak
ls
ls -l
```

## Output
```
ubuntu@server:~/inc1001_ops$ ls
shift_log.txt
ubuntu@server:~/inc1001_ops$ cp shift_log.txt shift_log_backup.txt
ubuntu@server:~/inc1001_ops$ ls
shift_log.txt  shift_log_backup.txt
ubuntu@server:~/inc1001_ops$ cat shift_log.txt
server check started
database connection is OK
ubuntu@server:~/inc1001_ops$ cat shift_log_backup.txt
server check started
database connection is OK
ubuntu@server:~/inc1001_ops$ ls -l
total 8
-rw-rw-r-- 1 ubuntu ubuntu 47 Dec 24 05:09 shift_log.txt
-rw-rw-r-- 1 ubuntu ubuntu 47 Dec 24 05:11 shift_log_backup.txt
ubuntu@server:~/inc1001_ops$ cp shift_log.txt shift_log.bak
ubuntu@server:~/inc1001_ops$ ls
shift_log.bak  shift_log.txt  shift_log_backup.txt
ubuntu@server:~/inc1001_ops$ ls -l
total 12
-rw-rw-r-- 1 ubuntu ubuntu 47 Dec 24 05:14 shift_log.bak
-rw-rw-r-- 1 ubuntu ubuntu 47 Dec 24 05:09 shift_log.txt
-rw-rw-r-- 1 ubuntu ubuntu 47 Dec 24 05:11 shift_log_backup.txt
```

## What I learned
- `cp source destination` copies a file and keeps the original
- All 3 files are 47 bytes, so the backups match the original
- `-rw-rw-r--` means owner and group can read/write, others can only read
