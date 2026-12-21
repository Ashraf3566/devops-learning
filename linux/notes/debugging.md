# Debugging Notes

Problems I hit, what caused them, and how I fixed them.

## Template

```markdown
### Problem title

**Level / context:** e.g. Bandit 1 → 2

**What happened:** The error or unexpected behaviour (paste the exact error).

**Cause:** Why it happened.

**Fix:** What I changed or ran.

**Lesson:** What I'll do differently next time.
```

---

### Example: `cat -` hangs instead of printing the file

**Level / context:** Bandit 1 → 2

**What happened:** Running `cat -` showed nothing and waited for input.

**Cause:** Many commands treat `-` as "read from standard input" rather than as a filename.

**Fix:** Give a path so it's treated as a file: `cat ./-`. Press `Ctrl+C` to escape the hang.

**Lesson:** When a filename looks like an option or special character, prefix it with `./`.

---

### `grep: data.txt: binary file matches`

**Level / context:** Bandit 9 → 10

**What happened:** Every `grep` I tried on `data.txt` printed only `binary file matches`, whatever options I added.

**Cause:** `data.txt` is binary data, despite its `.txt` name (`file data.txt` reports `data`). grep found a match but won't print lines from a binary file. Adding `-n` or `-w` didn't help, because the problem was the file, not the search. I was also searching for `-` when the level said `=`.

**Fix:** `grep -a "====" data.txt`. `-a` treats the file as text. I found it with `grep --help | grep -i binary`.

**Lesson:** Read the level goal before choosing a pattern. Don't trust file extensions: check with `file`. Search a command's help for the problem word instead of guessing option letters.

---

### `grep -I` printed nothing

**Level / context:** Bandit 9 → 10

**What happened:** No output at all.

**Cause:** `-I` means "treat binary files as having no match". That's the opposite of what I needed.

**Lesson:** `-I` is useful with `grep -r` to *skip* binary files. Read the description next to an option, not just its letter.

---

### `grep -u` printed the usage line; `grep -q` printed nothing

**What happened:** `grep -u` showed `Usage: grep [OPTION]... PATTERNS [FILE]...`. `grep -q` showed nothing.

**Cause:** When a command prints its usage line back, it doesn't recognise the option. `-q` (quiet) prints nothing on purpose and only sets the exit code.

**Fix:** `echo $?` after `grep -q` shows the result: `0` = found, `1` = not found.

---

### `E: Unable to locate package code_..._amd64.deb`

**Context:** Installing VS Code on my Ubuntu VM

**What happened:** `sudo apt install code_1.151.1-1797643246_amd64.deb` failed.

**Cause:** Without `./` or `/`, apt treats the argument as a **package name** and searches its online catalogue for it.

**Fix:** `sudo apt install ./code_*.deb`. `./` makes it a file path, and `*` saves typing the full name.

**Related mistakes on the way:**
- I'd first downloaded the `.tar.gz` (a compressed bundle). `apt` only installs `.deb` packages.
- `sudo apt install ./code` gave `Unsupported file ./code`: I pressed Enter instead of Tab, so the filename wasn't completed.

**Lesson:** Use Tab completion for long filenames. Know which file format a tool expects.

---

### `#!/bin/bashS` still ran in Code Runner

**Context:** First script in VS Code

**What happened:** A stray `S` in my shebang didn't cause an error.

**Cause:** Code Runner runs scripts as `bash file`, which ignores the shebang. Running `./hello.sh` uses the shebang, and fails with `bad interpreter: No such file or directory`.

**Lesson:** Test scripts the way they'll actually run: `chmod +x` and `./script.sh`.

---

### `Command 'lz' not found, but can be installed with: sudo apt install mtools`

**What happened:** A typo for `ls`, and Ubuntu suggested installing a package.

**Lesson:** Ubuntu's command-not-found helper is guessing. Read error messages before following their suggestions. I didn't need to install anything.
