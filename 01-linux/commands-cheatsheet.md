# Linux Commands Cheat Sheet

---

## 1. Shell & Session

| Command | Purpose |
|---|---|
| `echo $SHELL` | Show your default login shell |
| `echo $0` | Show the shell running right now |
| `cat /etc/shells` | List installed shells |
| `whoami` | Show the current user |
| `groups` | Show your groups (`sudo` = can elevate) |
| `sudo -i` | Open a root shell (prompt ends with `#`) |
| `tty` | Show the current terminal device (`/dev/ttyN` or `/dev/pts/N`) |
| `who` | Show logged-in users and their terminals |
| `history` | Show command history |
| `clear` | Clear the screen (same as `Ctrl+L`) |
| `exit` | End the session (same as `Ctrl+D` on an empty line) |

---

## 2. System Health

| Command | Purpose |
|---|---|
| `date` | Show local date and time |
| `date -u` | Show date and time in UTC |
| `date -Iseconds` | ISO 8601 timestamp |
| `uptime` | Uptime + load average (1, 5, 15 min) |
| `uptime -p` | Uptime in readable form |
| `nproc` | Number of CPU cores (compare with load average) |
| `df -h` | Disk space per filesystem, human-readable |
| `df -h /` | Disk space of the root filesystem only |
| `df -hT` | Disk space with filesystem type |
| `lsblk` | Disks and partitions as a tree |
| `free -h` | Memory usage (watch the `available` column) |
| `top` | Live view of processes and CPU usage (`q` to quit) |
| `cat /proc/cpuinfo` | Live CPU info from the kernel |

---

## 3. Navigation & Inspection

| Command | Purpose |
|---|---|
| `pwd` | Print the current directory (logical path) |
| `pwd -P` | Print the physical path (symlinks resolved) |
| `ls` | List contents of the current directory |
| `ls <dir1> <dir2>` | List contents of other directories |
| `ls -la <dir>` | List contents, incl. hidden, long format |
| `ls -d <dir>` | Show the directory itself, not its contents |
| `cd /abs/path` | Absolute path — starts from `/` |
| `cd rel/path` | Relative path — starts from current dir |
| `cd ..` / `cd ../..` | Up one / two levels |
| `cd` / `cd ~` | Go to home directory |
| `cd -` | Go back to the previous directory |
| `cd ~user` | Go to another user's home directory |
| `cd "dir name"` / `cd dir\ name` | Enter a directory whose name has spaces |
| `tree -L <n> <dir>` | Show the directory tree to depth n |
| `readlink -f <path>` | Show the final target of a path (resolves symlinks) |
| `mkdir <dir>` | Create a directory |
| `rmdir <dir>` | Remove an empty directory |
| `touch <file>` | Create an empty file (or update its timestamp) |
| `whereis <cmd>` | Binary, source and man page locations |
| `ps aux \| grep <name>` | Find a running process and its launch args |

---

## 4. Keyboard Shortcuts

| Key | Action |
|---|---|
| `↑` / `↓` | Previous / next command in history |
| `Ctrl+A` / `Ctrl+E` | Jump to start / end of line |
| `Ctrl+L` | Clear the screen |
| `Ctrl+C` | Interrupt the running command |
| `Ctrl+D` | End of input / exit the shell |
| `Ctrl+Shift+C` / `Ctrl+Shift+V` | Copy / paste in the terminal |
| Select + middle-click | Quick copy/paste |
| `Ctrl+Alt+F3` … `F6` | Switch to a virtual console |
