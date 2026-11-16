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
