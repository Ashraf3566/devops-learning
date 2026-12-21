# My Setup: VS Code on My Ubuntu VM

I run Ubuntu in VirtualBox on Windows, and I installed VS Code **inside** the VM. That way, scripts run in real Linux, with no Windows line-ending problems.

## Installing VS Code on Ubuntu

1. Download the **.deb** file from code.visualstudio.com (**Other platforms → Linux → .deb, x64**). Not the `.tar.gz`, and not the "CLI" options, which are command-line tools rather than the editor.
2. Install it:

```bash
cd ~/Downloads
sudo apt install ./code_*.deb
```

`./` is essential. Without it, apt searches its online catalogue for a package with that name. `*` matches the version number.

Simpler alternative: `sudo snap install code --classic`.

`amd64` in the filename means the same as x64. Check a machine's processor type with `uname -m`: `x86_64` is x64.

## Code Runner

The **Code Runner** extension runs the current file with `Ctrl+Alt+N`. Results appear in the **Output** panel.

Useful settings (`Ctrl+Shift+P` → **Open User Settings (JSON)**):

```json
{
    "editor.fontSize": 22,
    "editor.minimap.enabled": false,
    "files.eol": "\n",
    "code-runner.clearPreviousOutput": true,
    "code-runner.saveFileBeforeRun": true
}
```

- `files.eol` saves files with Linux line endings (LF).
- `saveFileBeforeRun` matters. An unsaved file gets copied to `/tmp` and run from there, so `ls` lists `/tmp` instead of my folder.

**Limits of Code Runner:**
- It runs `bash file`, so it **skips the shebang and the execute permission**.
- The Output panel can't take typing, so scripts that use `read` freeze. Either tick **Run In Terminal**, or run them myself in the terminal.

## How the terminal fits in

VS Code's terminal panel isn't a special shell. It's another window that starts a copy of the machine's own bash, the same program Ubuntu's Terminal app runs. Each window gets its own bash process, but they share the same files.

## My routine

1. Write the script in the editor.
2. Quick test: `Ctrl+Alt+N`, and read the result in Output.
3. Real test, the way a server runs it:

```bash
chmod +x hello.sh
./hello.sh
echo $?        # 0 = success
```

## Problems I hit

See [debugging notes](../../linux/notes/debugging.md): the apt `./` error, the `.tar.gz` download, and a typo in the shebang that Code Runner didn't catch.
