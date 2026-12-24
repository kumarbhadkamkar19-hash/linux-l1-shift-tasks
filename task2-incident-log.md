# Task 2: Incident Log Entry & Line Count

## Scenario
Recorded that the server check started, then appended that the database connection is OK without overwriting the first line. Verified the content and counted the lines.

## Commands
```
echo "server check started" > shift_log.txt
echo "database connection is OK" >> shift_log.txt
cat shift_log.txt
wc -l shift_log.txt
```

## Output
```
ubuntu@server:~/inc1001_ops$ echo "server check started" > shift_log.txt
ubuntu@server:~/inc1001_ops$ echo "database connection is OK" >> shift_log.txt
ubuntu@server:~/inc1001_ops$ cat shift_log.txt
server check started
database connection is OK
ubuntu@server:~/inc1001_ops$ wc -l shift_log.txt
2 shift_log.txt
```

## Mistake and fix
```
Mistake: typed "els" instead of "ls" -> Command 'els' not found
Fix: retyped the correct command: ls
```

## What I learned
- `>` writes to a file and overwrites the old content
- `>>` appends a line at the end without deleting the old content
- `wc -l` counts the lines in a file
