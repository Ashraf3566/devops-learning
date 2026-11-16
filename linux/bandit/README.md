# OverTheWire Bandit: Level Walkthroughs

Commands used and the approach for each level. Passwords are deliberately left out.

## Progress

| Level | Concept | Status | Screenshot |
|---|---|---|---|
| 0 → 1 | SSH login, reading a file | ⬜ | |
| 1 → 2 | Filenames starting with `-` | ⬜ | |
| 2 → 3 | Filenames with spaces | ⬜ | |
| 3 → 4 | Hidden files | ⬜ | |
| 4 → 5 | Finding human-readable files | ⬜ | |
| 5 → 6 | `find` by size and permissions | ⬜ | |
| 6 → 7 | `find` across the whole system | ⬜ | |
| 7 → 8 | `grep` | ⬜ | |
| 8 → 9 | `sort` and `uniq` | ⬜ | |
| 9 → 10 | `strings` | ⬜ | |
| 10 → 11 | Base64 | ⬜ | |

Mark ✅ when complete, and link the screenshot, e.g. `[view](screenshots/level-01.png)`.

---

## Level template

Copy this block for each new level.

```markdown
## Level X → Y

**Goal:** What the level asks for.

**Commands used:**
    command one
    command two

**Approach:** How I worked it out and why the commands work.

**What I learned:** New commands, flags or concepts.

**Screenshot:** ![Level X](screenshots/level-0X.png)
```

---

## Level 0 → 1

**Goal:** Log in over SSH and read the password from a file in the home directory.

**Commands used:**
```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
ls -la
cat readme
```

**Approach:** _Add your notes here._

**What I learned:** _Add your notes here._

**Screenshot:** _Add `screenshots/level-00.png`_
