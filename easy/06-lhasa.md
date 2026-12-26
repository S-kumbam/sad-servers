# 6. "Lhasa": Easy Math

**Scenario:** https://sadservers.com/scenario/lhasa
**Level:** Easy · **Type:** Do · **Time:** 15 min

> Reference solution. I may replace it with my own.

## Problem
`/home/admin/scores.txt` has two columns: a line number and a score.
Compute the **average of the second column** and write it to `/home/admin/solution`
with exactly two decimal digits and **no rounding** (truncate: 21.349 → 21.34, 33.1 → 33.10).
The file must end with a newline.

**Check:** `md5sum /home/admin/solution` returns `6d4832eb963012f6d8a71a60fac77168`.

## Solution
```bash
cd /home/admin
head scores.txt                     # look at the data

# Exact sum of column 2, and the number of scores
sum=$(awk '{print $2}' scores.txt | paste -sd+ - | bc)
n=$(awk 'END {print NR}' scores.txt)

# bc with scale=2 truncates (does not round) to 2 decimals
echo "scale=2; $sum / $n" | bc > solution

cat solution
md5sum solution
```

## Commands explained
| Command | What it does |
|---|---|
| `head file` | Shows the first 10 lines, to check the format. |
| `cd /home/admin` | Changes to the folder that holds the data. |
| `awk '{print $2}' file` | Prints the second column, the score. |
| `paste -sd+ -` | Joins all the lines into one (`-s`) with `+` between them (`-d+`), reading from the pipe (`-`). The result looks like `10+20+30`. |
| `awk 'END {print NR}' file` | Prints the number of lines read (`NR`), even if the last line has no newline. |
| `$( ... )` | Command substitution: stores the command's output in a variable. |
| `echo "scale=2; a / b" \| bc` | `bc` is a calculator. `scale=2` keeps 2 digits after the decimal point and **cuts off** the rest instead of rounding. `bc` also ends its output with a newline. |
| `> solution` | Writes the output to the `solution` file. |
| `cat solution` | Shows the answer you saved. |
| `md5sum file` | Prints the MD5 hash to compare with the expected one. |

## Why not `printf "%.2f"`?
`awk '{s+=$2} END {printf "%.2f\n", s/NR}'` **rounds** (21.349 → 21.35), which fails the check.
`bc` with `scale` truncates, which is what the task asks for.

Summing in `awk` with a plain `print s` is risky too: it shows non-integer totals with only 6 significant
digits. `bc` does exact decimal arithmetic, so the sum isn't changed before the division.

[← Back to the index](../README.md)
