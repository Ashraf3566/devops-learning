# Linux Command Notes

## Listing files: `ls`

| Command | What it does |
|---|---|
| `ls` | Names of visible files in the current folder |
| `ls -la` | Long format, including hidden files, sizes in bytes |
| `ls -lah` | Same as `-la`, but sizes are human-readable (`4.0K`, `1.2M`) |
| `ls -R` | Names only, recursively through every subfolder |
| `ls -lahR` | Full details and hidden files, recursively |

Flags:
- `-l`: long format (permissions, owner, group, size, date, name)
- `-a`: all, including hidden files (names starting with `.`)
- `-h`: human-readable sizes (only works with `-l`)
- `-R`: recursive

## Reading files

| Command | What it does |
|---|---|
| `cat file` | Prints the whole file |
| `less file` | Scrollable viewer (`Space`/`b` to page, `/word` to search, `q` to quit) |
| `head file` | First 10 lines (`-n 20` for 20 lines) |
| `tail file` | Last 10 lines |
| `tail -f file` | Follows the file live as new lines are added (`Ctrl+C` to stop) |
| `tail -F file` | Like `-f`, but survives log rotation |

`head` has no `-f`: it only shows the start of a file, so there's nothing to follow.

## Tricky filenames

| Situation | Command |
|---|---|
| File named `-` | `cat ./-` |
| Filename with spaces | `cat "spaces in this filename"` or `cat spaces\ in\ this\ filename` |
| Filename starting with `-` | `cat ./-file` or `cat -- -file` |
