# 2. "Saskatoon": counting IPs

**Scenario:** https://sadservers.com/scenario/saskatoon
**Level:** Easy · **Type:** Do · **Time:** 15 min

> Reference solution. I may replace it with my own.

## Problem
`/home/admin/access.log` is a web server log where each line starts with the client IP.
Find the IP address with the most requests and write it to `/home/admin/highestip.txt`.
(The right IP appears 482 times and there is no tie.)

**Check:** the SHA1 of `highestip.txt` is `6ef426c40652babc0d081d438b9f353709008e93`.

## Solution
```bash
cd /home/admin

# See the top IPs and their counts
awk '{print $1}' access.log | sort | uniq -c | sort -nr | head -5

# Write only the top IP to the answer file
awk '{print $1}' access.log | sort | uniq -c | sort -nr | head -1 | awk '{print $2}' > highestip.txt

# Verify: the count should be 482
cat highestip.txt
grep -c -F -f highestip.txt access.log
sha1sum highestip.txt
```

## Commands explained
| Command | What it does |
|---|---|
| `cd /home/admin` | Changes to the folder that holds the log. |
| `awk '{print $1}' access.log` | Prints the first whitespace-separated field of each line, which is the IP. |
| `sort` | Sorts the IPs so identical ones sit next to each other (`uniq` only merges adjacent lines). |
| `uniq -c` | Collapses repeated lines and prefixes each with its count. |
| `sort -nr` | Sorts numerically (`-n`) in reverse (`-r`), so the biggest count is first. |
| `head -1` | Keeps only the first line (the top IP). `head -5` shows the top five. |
| `awk '{print $2}'` | From `  482 1.2.3.4`, prints just the IP (field 2). |
| `> highestip.txt` | Redirects output into the file (overwrites it). |
| `cat highestip.txt` | Prints the file so you can see the answer you saved. |
| `grep -c -F -f highestip.txt access.log` | Counts matching lines (`-c`), taking the pattern from a file (`-f`) and treating it as plain text (`-F`), so the dots in the IP aren't wildcards. |
| `sha1sum <file>` | Prints the file's SHA1 hash so you can compare with the expected value. |

## Tip
`cut -d' ' -f1 access.log` does the same job as `awk '{print $1}'`.

[← Back to the index](../README.md)
