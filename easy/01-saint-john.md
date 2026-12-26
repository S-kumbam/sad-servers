# 1. "Saint John": what is writing to this log file?

**Scenario:** https://sadservers.com/scenario/saint-john
**Level:** Easy · **Type:** Fix · **Time:** 10 min

> Reference solution. I may replace it with my own.

## Problem
A test program keeps writing to `/var/log/bad.log` and is filling up the disk.
Find that program and stop it. The program is no longer needed. **Do not delete the log file.**

**Check:** the size of the log file stops changing.

## Solution
```bash
# 1. Confirm the file is growing
ls -l /var/log/bad.log; sleep 5; ls -l /var/log/bad.log

# 2. Find which process has the file open
sudo lsof /var/log/bad.log
#    (alternative) sudo fuser -v /var/log/bad.log

#    (optional) see what the program is before stopping it
ps -fp <PID>

# 3. Kill that process, using the PID from the output above
sudo kill <PID>

# 4. Verify the file size no longer changes
ls -l /var/log/bad.log; sleep 5; ls -l /var/log/bad.log
```

## Commands explained
| Command | What it does |
|---|---|
| `ls -l <file>` | Shows file details, including size in bytes. Running it twice a few seconds apart shows whether the file is growing. |
| `sleep 5` | Pauses for 5 seconds. |
| `sudo <command>` | Runs the command as root, so you can see and stop processes owned by other users. |
| `lsof <file>` | "List open files". With a path, it prints every process that has that file open: command name, **PID**, user, and file descriptor (a `w` in the FD column means open for writing). |
| `fuser -v <file>` | Another way to show which PIDs are using a file. `-v` gives a verbose table. |
| `kill <PID>` | Sends SIGTERM (signal 15) to the process so it exits cleanly. If it ignores that, `kill -9 <PID>` sends SIGKILL, which can't be ignored. |
| `ps -fp <PID>` | Shows the full command line of a PID, useful to see which script it is before killing it. |

## Why not just delete the file?
Deleting a file that a process still holds open doesn't free disk space: the process keeps writing to the deleted inode. The fix is to stop the writer.

[← Back to the index](../README.md)
