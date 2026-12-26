# 4. "Taipei": Come a-knocking

**Scenario:** https://sadservers.com/scenario/taipei
**Level:** Easy · **Type:** Hack · **Time:** 15 min

> Reference solution. I may replace it with my own.

## Problem
A web server on port 80 is protected with **port knocking**. Find the single "knock"
(one SYN to one port, not a sequence) that opens it, so that `curl localhost` works.
You don't have root access.

**Check:** `curl localhost` returns the expected message.

> The knock port is intentionally not written here. Follow the steps to find it yourself.

## Solution
```bash
# 1. Port 80 doesn't answer at first
curl -m 3 localhost

# 2. Scan every port. One of the probes is the knock.
nmap -p- localhost

# 3. Now the web server answers
curl localhost
```
This is enough to pass the check. The scan sends the right knock, but its output doesn't say which port it was.

## Optional: find out which port it is
Scan in blocks and test port 80 after each one. Do this on a **fresh server**, before the full scan:
once port 80 is open, every test succeeds and tells you nothing.

```bash
start=1; end=65535; step=1000

for ((p = start; p <= end; p += step)); do
  last=$((p + step - 1))
  if ((last > end)); then last=$end; fi
  nmap -Pn -p "$p-$last" localhost > /dev/null
  if curl -s -m 1 localhost > /dev/null; then
    echo "The knock port is between $p and $last"
    break
  fi
done
```
Then start another fresh server, set `start` and `end` to the block it printed, and use `step=1` to get the exact port.
On a new server you can then knock once and connect:

```bash
nmap -Pn -p <port> localhost
curl localhost
```

## Commands explained
| Command | What it does |
|---|---|
| `curl localhost` | Sends an HTTP GET to port 80 on this machine and prints the reply. |
| `curl -m 3` | Gives up after 3 seconds instead of hanging. |
| `curl -s` | Silent: hides the progress meter and error messages. |
| `nmap -p- localhost` | Port scanner. `-p-` covers all 65535 TCP ports. Each probe starts with a SYN, so one of them is the knock. |
| `nmap -Pn -p A-B localhost` | Scans only ports A to B. `-Pn` skips the "is the host up" check. |
| `for ((...)); do ... done` | Bash loop that moves through the ports one block at a time. |
| `last=$((...))` | Does arithmetic to work out the last port of the block. |
| `if ...; then ... fi` | Runs the inner commands only if the condition succeeds. `curl` succeeds only if port 80 answered. |
| `> /dev/null` | Throws the output away; only success or failure matters here. |
| `echo` / `break` | Prints the block that worked, then leaves the loop. |

## What is port knocking?
A daemon (like `knockd`) watches for connection attempts to secret ports. When it sees the right
"knock", it changes the firewall to open a real service (here port 80).

[← Back to the index](../README.md)
