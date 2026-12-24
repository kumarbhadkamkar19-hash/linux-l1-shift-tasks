# Task 4: Server Health Snapshot (Disk & RAM)

## Scenario
A monitoring alert asked me to check whether disk space or memory is running low on the host. Checked disk usage and RAM in human-readable format.

## Commands
```
df -h
free -h
```

## Output
```
ubuntu@server:~/inc1001_ops$ df -h
Filesystem       Size  Used Avail Use% Mounted on
/dev/root        6.7G  2.6G  4.1G  40% /
tmpfs            455M     0  455M   0% /dev/shm
tmpfs            182M  884K  181M   1% /run
efivarfs         128K  3.3K  120K   3% /sys/firmware/efi/efivars
tmpfs            455M     0  455M   0% /tmp
/dev/nvme0n1p13  989M  163M  759M  18% /boot
/dev/nvme0n1p15  105M  6.3M   99M   7% /boot/efi
tmpfs             91M  8.0K   91M   1% /run/user/1000
(small "none" credential mounts omitted)

ubuntu@server:~/inc1001_ops$ free -h
               total        used        free      shared  buff/cache   available
Mem:           908Mi       303Mi       429Mi       2.7Mi       284Mi       605Mi
Swap:             0B          0B          0B
```

## Analysis
- Disk: `/` is 40% used (2.6G of 6.7G), so disk is healthy. Alert level would be near 100%.
- RAM: 605Mi available out of 908Mi, so memory is healthy.
- Swap is 0B, which is normal on a small EC2 instance, but a memory spike could kill processes.

## What I learned
- `df -h` shows disk usage, check `Use%` for `/`
- `free -h` shows RAM, check the `available` column
- `-h` means human-readable (GB, MB)
