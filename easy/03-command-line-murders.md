# 3. "The Command Line Murders"

**Scenario:** https://sadservers.com/scenario/command-line-murders
**Level:** Easy · **Type:** Do · **Time:** 20 min

> Reference solution. I may replace it with my own.

## Problem
A detective game played with Linux text tools, with a twist: the answer differs from the original game.
Write the murderer's name to `/home/admin/mysolution`, for example `echo "John Smith" > ~/mysolution`.
Hints are at the base of `/home/admin/clmystery`.

**Check:** `md5sum ~/mysolution` returns `9bba101c7369f49ca890ea96aa242dd5`.

> The murderer's name is intentionally not written here. Follow the steps to find it yourself.

## Approach
```bash
cd ~/clmystery
ls
cat instructions            # how the game works
cat hint1                   # hints, read only as needed
                            # (skip the 'solution' file if you don't want a spoiler)

cd mystery
ls                          # crimescene, people, interviews/, streets/, vehicles, memberships/

# 1. Pull the clues out of the crime scene report
grep "CLUE" crimescene

# 2. Look people up by a detail from the clues (e.g. a name, gender, age)
grep -i "<name or detail>" people

# 3. People's addresses point to a street file and a line number; read that line
sed -n '<line>p' streets/<Street_Name>
#    or: head -n <line> streets/<Street_Name> | tail -1

# 4. That line gives an interview number; read the interview
cat interviews/interview-<number>

# 5. Use the vehicle clues (plate, make, colour, height) to filter suspects
grep -A 5 "<partial plate>" vehicles

# 6. Cross-check suspects against the membership lists named in the clues
grep -l "<suspect name>" memberships/*
grep -c "<suspect name>" memberships/<Club>

# 7. Write and verify the answer
echo "First Last" > ~/mysolution
md5sum ~/mysolution
```

## Commands explained
| Command | What it does |
|---|---|
| `cd <folder>` | Changes folder. `~` is your home folder, `/home/admin`. |
| `ls` | Lists the files in the current folder. |
| `cat file` | Prints a whole file, such as the instructions, a hint or an interview. |
| `grep "CLUE" file` | Prints only lines containing `CLUE`. `-i` ignores case. |
| `grep -A 5 pattern file` | Prints each match plus the 5 lines **A**fter it (vehicle records span several lines). `-B` prints lines before. |
| `grep -l pattern files` | Lists only the **names** of files that contain a match. |
| `grep -c pattern file` | Counts matching lines. |
| `sed -n '173p' file` | Prints only line 173. `-n` stops sed from printing every line. |
| `head -n N file \| tail -1` | Another way to print line N: `head` keeps the first N lines and `tail -1` keeps the last of those. |
| `echo "text" > file` | Writes text into a file. |
| `md5sum file` | Prints the MD5 hash, to compare with the expected one. |

[← Back to the index](../README.md)
