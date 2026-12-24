# Task 5: Ticket Closure & Safe Server Cleanup

## Scenario
Ticket #INC1001 is resolved. Removed the backup files, went back to the home directory, tested `rmdir`, removed the whole ticket folder with `rm -r` and verified.

## Commands
```
ls
rm shift_log.bak shift_log_backup.txt
ls
cd ..
pwd
ls
rmdir inc1001
rm -r inc1001
rm -r inc1001_ops
ls -l
```

## Output
```
ubuntu@server:~/inc1001_ops$ ls
shift_log.bak  shift_log.txt  shift_log_backup.txt
ubuntu@server:~/inc1001_ops$ rm shift_log.bak shift_log_backup.txt
ubuntu@server:~/inc1001_ops$ ls
shift_log.txt
ubuntu@server:~/inc1001_ops$ cd ..
ubuntu@server:~$ pwd
/home/ubuntu
ubuntu@server:~$ ls
inc1001_ops  lab  newlogfile
ubuntu@server:~$ rmdir inc1001
rmdir: failed to remove 'inc1001': No such file or directory
ubuntu@server:~$ rm -r inc1001
rm: cannot remove 'inc1001': No such file or directory
ubuntu@server:~$ rm -r inc1001_ops
ubuntu@server:~$ ls -l
total 8
drwxrwxr-x 2 ubuntu ubuntu 4096 Dec 24 04:41 lab
drwxrwxr-x 2 ubuntu ubuntu 4096 Dec 24 05:03 newlogfile
```

## Mistake and fix
```
Mistake: typed "inc1001" instead of "inc1001_ops" -> No such file or directory
Reason: the folder name was incomplete, so rmdir and rm -r could not find it
Fix: used the full name: rm -r inc1001_ops
```

## What I learned
- `rm` deletes files, `rmdir` only deletes EMPTY folders
- `rm -r` deletes a folder with everything inside, so I check the folder name first
- Always verify with `ls -l` after cleanup
