# Lab 4: Streams and redirection

**Goal:** Control where a command's input, output and errors go.

## 1. Standard output (stdout)

```bash
echo this is a test file > input.txt    # > writes to a file, replacing its contents
echo another line >> input.txt          # >> adds to the end
cat input.txt
```

## 2. Standard input (stdin)

```bash
cat < input.txt     # feeds the file into cat as its input
```

## 3. Standard error (stderr)

```bash
ls nonexistent 2> error.txt     # 2> sends only errors to the file
cat error.txt                   # "No such file or directory"
```

## 4. Output and errors together

```bash
ls nonexistent my_directory_copy &> all.txt   # &> sends both stdout and stderr
```

## 5. Throwing errors away

```bash
ls nonexistent 2> /dev/null   # error discarded, nothing printed
cat /dev/null                 # empty: /dev/null keeps nothing
```

## What I learned

- Output and errors are separate streams, so they can go to different places.
- `/dev/null` is useful for hiding noise. In Bandit level 6 → 7, `2>/dev/null` hid hundreds of "Permission denied" errors from `find`.
- `&>` works in bash and zsh. The portable version is `> file 2>&1`.
