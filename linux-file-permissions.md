# Linux File Permissions: What I Learned by Trying It

## What are file permissions?

Every file and folder on Linux (and macOS) has rules about who can do what with it. Run `ls -l` and you'll see something like this:

```
-rw-r--r--  1 tevy  staff  0 testing.txt
```

The first part, `-rw-r--r--`, is the permissions. It breaks into four pieces:

- `-` means it's a regular file (a folder shows `d`)
- `rw-` is the **owner**: can read and write
- `r--` is the **group**: can only read
- `r--` is **everyone else**: can only read

Each group has three slots, always in the same order: read (`r`), write (`w`), run (`x`). A dash means that switch is off.

## The number version

Each switch has a value: read = 4, write = 2, run = 1. Add up the ones that are on, one digit per group.

- `rw-r--r--` → 6, 4, 4 → **644**
- `rw-------` → 6, 0, 0 → **600**
- `r--------` → 4, 0, 0 → **400**

## What I tried

1. Made an empty file with `touch testing.txt`.
2. Checked it with `ls -l`. It was `644`.
3. Changed it with `chmod 600 testing.txt`. Now only I could read and write it.
4. Made it read-only with `chmod 400 testing.txt`.
5. Tried `echo hello > testing.txt`. The terminal said **permission denied**, even though I own the file.

So permissions apply to the owner too. The write switch was off, so the write was refused.

## Why this matters for security

If a file with passwords had `644`, any other user on the machine could read it. Secrets files should be `600`, so only the owner can touch them. Finding files that are more open than they need to be is a common part of checking a system for weaknesses.

## A mistake I made

I tried `cd testing.txt` and got "no such file or directory." `cd` only walks into folders. For files, you use `cat`, `less`, or `nano` instead.

I also noticed that `rm` still let me delete the read-only file after asking me to confirm. That's because deleting a file depends on the permissions of the **folder** it's in, not on the file itself.
