# Lab 2: Groups

**Goal:** Create groups, add a user to them, then clean up.

## 1. Create a group

```bash
cat /etc/group             # every group on the system
sudo groupadd devops
grep devops /etc/group     # confirm it exists
```

## 2. Add a user to the group

```bash
sudo usermod -aG devops newuser1
su - newuser1
groups                     # lists newuser1's groups, now including devops
exit
```

## 3. Add a user to several groups at once

```bash
sudo groupadd admin1
sudo usermod -aG admin,admin1 newuser1    # comma-separated, no space
```

## 4. Remove a user from a group, then delete the group

```bash
sudo gpasswd -d newuser1 devops   # remove newuser1 from devops
sudo groupdel devops              # delete the group
grep devops /etc/group            # no output: it's gone
```

## What I learned

- Groups are stored in `/etc/group`. Users can belong to many groups.
- Groups let me give permissions to a whole team at once, instead of user by user.
- **Mistake I made:** I first wrote `admin, admin1` with a space after the comma. The shell splits on spaces, so `usermod` sees two separate arguments and the command fails. The group list must have no spaces.
