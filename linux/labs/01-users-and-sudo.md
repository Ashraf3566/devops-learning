# Lab 1: Users and sudo

**Goal:** Create a new user, give it sudo access, then take it away again.

## 1. Create a user and switch to it

```bash
sudo useradd -m ashraf356     # -m creates a home folder
sudo passwd ashraf356         # set a password
su - ashraf356                # switch to the new user
whoami                        # confirm: ashraf356
```

## 2. Check for sudo access

```bash
sudo apt-get update
```

This fails: **new users don't have sudo privileges by default.**

## 3. Grant sudo

```bash
exit                               # back to my main user
sudo usermod -aG sudo ashraf356    # add to the sudo group
su - ashraf356
sudo apt-get update                # now works
sudo ls /root                      # a sudo user can read root's home folder
```

## 4. Remove sudo

```bash
exit
sudo deluser ashraf356 sudo        # remove from the sudo group
su - ashraf356
sudo ls /root                      # fails again
```

## What I learned

- Sudo access is controlled by membership of the `sudo` group (on Ubuntu).
- `-aG` **appends** a group. Without `-a`, `usermod -G` would replace all the user's groups.
- Group changes only apply to new logins, which is why I switch user again after each change.
- **Least privilege:** give sudo only to users who need it, and remove it when they don't.
