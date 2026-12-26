# 5. "Resumable Server": Linux Upskill Challenge

**Scenario:** https://sadservers.com/scenario/luc
**Level:** Easy · **Type:** Do · **Time:** 30 min

> Reference solution. I may replace it with my own.

## Problem
A Debian 11 server with no set challenge. It's a sandbox meant for guided tutorials such as the
[Linux Upskill Challenge](https://linuxupskillchallenge.org/). It has no outgoing internet access.
It stops after 30 minutes, and you can restart it from your dashboard and carry on.

**Check:** none. There is no test for this scenario.

## Useful commands to practise
```bash
# Who and where am I
whoami; hostname; pwd
uname -a                    # kernel and architecture
cat /etc/os-release         # distro and version
uptime                      # how long it's been up and load average

# Resources
free -h                     # memory
df -h                       # disk space per filesystem
du -sh /var/log/*           # size of each item in a folder
lscpu                       # CPU info

# Processes and services
ps aux | head
top                         # live view (press q to quit)
systemctl list-units --type=service --state=running
journalctl -n 50            # last 50 log lines

# Files and permissions
ls -la ~
mkdir -p ~/practice && cd ~/practice
touch notes.txt; chmod 640 notes.txt; ls -l notes.txt

# Networking
ip addr                     # interfaces and IPs
ss -tulpn                   # listening ports
```

## Commands explained
| Command | What it does |
|---|---|
| `whoami` | Prints the current user name. |
| `hostname` | Prints the server's name. |
| `pwd` | Prints the current folder. |
| `uname -a` | Prints kernel name, version and architecture. |
| `cat /etc/os-release` | Shows the distribution name and version. |
| `uptime` | Shows how long the server has been up and its load average over 1, 5 and 15 minutes. |
| `free -h` / `df -h` | Memory and disk usage in human-readable units. |
| `du -sh path` | Total size of a file or folder (`-s` summary, `-h` human-readable). |
| `lscpu` | Shows the CPU model, core count and architecture. |
| `ps aux` | Lists all processes with user, CPU, memory and command. |
| `head` | Keeps only the first 10 lines of long output. |
| `top` | Live, refreshing view of processes. Press `q` to quit. |
| `systemctl list-units --type=service` | Lists systemd services. `--state=running` keeps only the running ones. |
| `journalctl -n 50` | Shows the last 50 entries of the systemd journal. Without root you may only see your own. |
| `ls -la ~` | Lists everything in your home folder, including hidden files (`-a`), with details (`-l`). |
| `mkdir -p path` | Creates a folder and any missing parents, with no error if it already exists. |
| `cd path` | Changes folder. `&&` runs it only if the command before it worked. |
| `touch file` | Creates an empty file, or updates its timestamp if it exists. |
| `chmod 640 file` | Owner read/write, group read, others nothing. |
| `ip addr` | Shows network interfaces and their IP addresses. |
| `ss -tulpn` | Lists TCP (`-t`) and UDP (`-u`) listening (`-l`) sockets, with process (`-p`) and numeric ports (`-n`). Without root it only names your own processes. |

[← Back to the index](../README.md)
