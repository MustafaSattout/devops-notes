# Chapter 1 — What Is the Shell?

> **Book:** *The Linux Command Line* (3rd ed.) — William Shotts
> **Practice environment:** Ubuntu (VirtualBox VM), bash

---

## Table of Contents

1. [Shell vs. Terminal](#1-shell-vs-terminal)
2. [The Prompt](#2-the-prompt)
3. [Command History](#3-command-history)
4. [Cursor Movement](#4-cursor-movement)
5. [Mouse, Copy/Paste and Focus](#5-mouse-copypaste-and-focus)
6. [First Commands](#6-first-commands)
7. [Virtual Consoles](#7-virtual-consoles)
8. [Ending a Session](#8-ending-a-session)
9. [Lessons Learned (Mistakes I Made)](#9-lessons-learned-mistakes-i-made)
10. [DevOps Connections](#10-devops-connections)
11. [Exercises](#11-exercises)

---

## 1. Shell vs. Terminal

| Concept | What it is | Examples |
|---|---|---|
| **Shell** | Program that reads keyboard commands and passes them to the OS to run | `bash`, `sh`, `zsh` |
| **Terminal emulator** | GUI window that displays text and sends keystrokes to the shell | GNOME Terminal, konsole |
| **tty** | A real terminal device provided by the kernel (virtual console) | `/dev/tty3` |
| **pts** | A *pseudo*-terminal created by a program (terminal window, SSH, `exec -it`) | `/dev/pts/0` |

- `bash` = **B**ourne **A**gain **SH**ell — an enhanced replacement for `sh`, the original Unix shell written by Steve Bourne.
- `bash` is the default shell on almost every Linux distribution.

```bash
echo $SHELL        # your default login shell
echo $0            # the shell running right now
bash --version     # bash version
cat /etc/shells    # all shells installed on the system
```

Ubuntu shortcuts: `Ctrl+Alt+T` opens a terminal, `Ctrl+Shift+T` opens a new tab.

---

## 2. The Prompt

```
mustafa@ubuntu:~$
```

| Part | Meaning |
|---|---|
| `mustafa` | username |
| `ubuntu` | hostname |
| `~` | current working directory (`~` = home) |
| `$` | running as a regular user |
| `#` | running as **root** (superuser) |

> The book shows `[me@linuxbox ~]$`; Ubuntu uses `user@host:dir$`. Same information, different format (customizing it is covered in Chapter 13).

**`$` does not mean "no admin rights".** It means you are *not running as root right now*. A user in the `sudo` group can still get admin rights on demand.

```bash
groups       # if "sudo" is listed, you can elevate
sudo -i      # open a root shell -> prompt ends with #
whoami       # root
exit         # back to the regular user
```

### Unknown commands

```bash
kaekfjaeifj
# kaekfjaeifj: command not found
```

On Ubuntu, a helper called **command-not-found** (not bash itself) may add suggestions:

| Typed | Response | Why |
|---|---|---|
| `clera` | `can be installed with: sudo snap install clera` | a snap with that exact name exists |
| `testy` | `did you mean: command 'test' from deb ...` | name is close to existing commands |
| `clearrr` | `command not found` | nothing similar |

> ⚠️ Never install a suggested package blindly — `clera` has nothing to do with `clear`.
> These suggestions don't exist in minimal containers or other distros.

---

## 3. Command History

- `↑` recalls the previous command, `↓` moves forward again.
- Most distros keep the last **1,000** commands by default.

```bash
history              # numbered list of past commands
history 10           # last 10
echo $HISTSIZE       # commands kept in memory (1000 on Ubuntu)
echo $HISTFILESIZE   # commands kept in the file (2000 on Ubuntu)
cat ~/.bash_history  # the history file
```

> History is written to `~/.bash_history` when the session ends, so the latest commands may not be in the file yet.

---

## 4. Cursor Movement

Recall a command with `↑`, then use `←` / `→` to edit it instead of retyping.

| Key | Action |
|---|---|
| `Ctrl+A` | jump to start of line |
| `Ctrl+E` | jump to end of line |
| `Ctrl+L` | clear the screen (same as `clear`) |

(Full list of editing shortcuts: Chapter 8.)

---

## 5. Mouse, Copy/Paste and Focus

| Action | How |
|---|---|
| Copy | `Ctrl+Shift+C` |
| Paste | `Ctrl+Shift+V` |
| Quick copy/paste | select text with the mouse (or double-click a word), then **middle-click** to paste |

- `Ctrl+C` / `Ctrl+V` **do not** copy/paste in a terminal — these control codes predate Windows and mean something else to the shell.
- `Ctrl+C` **interrupts the running command** (try `sleep 100`, then `Ctrl+C`).

**Focus follows mouse** (window receives input when the mouse is over it) makes middle-click pasting faster. On GNOME:

```bash
gsettings set org.gnome.desktop.wm.preferences focus-mode 'mouse'   # enable
gsettings set org.gnome.desktop.wm.preferences focus-mode 'click'   # default
```

---

## 6. First Commands

### `date` — current date and time

```bash
date                       # Wed Dec  9 06:22:44 PM +03 2026
date -u                    # same moment in UTC
date +"%Y-%m-%d %H:%M"     # custom format
date -Iseconds             # ISO 8601, good for logs
```

`+03` in the output is the offset from UTC. Servers, containers and logs usually run in **UTC** — always convert before comparing times.

### `uptime` — how long the system has run + load

```bash
uptime
# 14:31:32 up 11 min,  1 user,  load average: 4.50, 3.14, 1.37
uptime -p                  # up 11 minutes
nproc                      # number of CPU cores
```

**Load average** = average number of processes running or waiting for the CPU, over the last **1, 5 and 15 minutes**.

| Load compared to `nproc` | Meaning |
|---|---|
| much lower | idle / comfortable |
| ≈ equal | fully used |
| higher | processes are waiting → **pressure** |

- Reading the trend: `4.50, 3.14, 1.37` → 1-min > 5-min > 15-min → load is **rising**.
- Right after boot, the 15-min value isn't meaningful yet.

### `df` — free disk space

```bash
df -h          # human-readable sizes (most used form)
df -h /        # root filesystem only
df -h ~        # filesystem holding your home directory
df -hT         # add filesystem type column
df -h -x tmpfs -x efivarfs   # hide virtual filesystems
lsblk          # disks and partitions as a tree
```

Reading typical lines:

| Line | Meaning |
|---|---|
| `/dev/sda2` → `/` | the real disk — the line that matters |
| `/dev/sda1` → `/boot/efi` | small EFI boot partition |
| `tmpfs` | filesystem **in RAM**, wiped on reboot |
| `efivarfs`, `none` | virtual system filesystems — ignore |
| `/dev/sr0` at 100% | a mounted CD/ISO (read-only) — 100% is normal |

**Is `/home` on its own partition?** Look for `/home` in the `Mounted on` column. If it's not there, `/home` is just a directory on `/`. Quick check: `df -h ~`.

### `free` — memory

```bash
free -h
#                total        used        free      shared  buff/cache   available
# Mem:           7.2Gi       1.4Gi       2.6Gi        18Mi       3.5Gi       5.8Gi
# Swap:          4.0Gi          0B       4.0Gi
```

| Column | Meaning |
|---|---|
| `used` | memory used by programs |
| `free` | memory nobody is using at all |
| `buff/cache` | memory used as disk cache — reclaimable when needed |
| **`available`** | ⭐ memory actually available for new programs |

```
available ≈ free + reclaimable part of buff/cache
   5.8    ≈ 2.6  + ~3.2
```

- A small `free` value is **not** a problem — Linux deliberately uses idle RAM as cache. Watch `available`.
- Heavy **swap** usage on a server is an early sign of memory shortage.

---

## 7. Virtual Consoles

Text sessions keep running behind the graphical desktop.

| Shortcut (Ubuntu / GNOME) | Result |
|---|---|
| `Ctrl+Alt+F3` … `F6` | text console with a login prompt |
| `Ctrl+Alt+F2` (or `F1`) | back to the graphical desktop |

> The book says `Alt+F7` returns to the GUI; on modern Ubuntu the desktop usually lives on tty1/tty2.

```bash
tty    # /dev/tty3 on a virtual console, /dev/pts/0 in a terminal window
who    # who is logged in and on which terminal
```

Practical use: if the GUI freezes, switch to tty3, log in, and kill the stuck process with `top`.

---

## 8. Ending a Session

| Method | |
|---|---|
| close the terminal window | |
| `exit` | |
| `Ctrl+D` | on an empty line = "end of input" |

---

## 9. Lessons Learned (Mistakes I Made)

### `printf` is not `echo`

```bash
printf hello world     # prints: hello    (and the prompt sticks to it)
```

Two separate problems:

1. **The first argument is a format string.** `hello` became the format; `world` was an extra argument with no `%s` placeholder, so it was ignored.
2. **`printf` never adds a newline**, unlike `echo`.

```bash
printf "hello world"        # still sticks to the prompt
printf "hello world\n"      # ✅
printf "%s %s\n" hello world        # ✅ proper use of the format string
printf "Disk usage: %s\n" "45%"
```

> In scripts, `printf` is preferred over `echo` because its behavior is consistent across shells (`echo -e` / `\n` handling differs between bash and sh).

### `free` vs. `available`

I first read the gap between `free` (2.6Gi) and `available` (5.8Gi) as "small". It's actually **large** (more than 2×) — and the reason is exactly the reclaimable `buff/cache`.

### Load average with several `yes` processes

```bash
yes > /dev/null      # infinite loop printing "y", output discarded
```

| Part | Role |
|---|---|
| `yes` | prints `y` forever, as fast as possible |
| `>` | redirection — send output somewhere else (Chapter 6) |
| `/dev/null` | discards anything written to it |

- `yes` is **single-threaded**: one copy uses one full core and adds ≈ **1.0** to the load.
- I ran it in several tabs → load reached **4.50** on a 4-core machine → more processes than cores → processes waiting.
- Stop it with `Ctrl+C`. To check how many copies run: `top` (quit with `q`).

```bash
# Seeing it in one tab (preview of later chapters: & and for loops)
for i in 1 2 3 4 5 6; do yes > /dev/null & done
top           # 6 copies sharing 4 cores, ~66% CPU each
uptime        # after a minute, approaches 6.0
killall yes   # ⚠️ stop them all
```

---

## 10. DevOps Connections

- **Containers often have no `bash`.** Alpine images ship only `sh` (from BusyBox); distroless images have no shell at all. Reasons: smaller images (faster pull/deploy), smaller attack surface (fewer CVEs, less for an attacker to use), and a container is meant to be one process, not a machine to log into.

  | Image type | Shell? |
  |---|---|
  | Debian / Ubuntu based | `bash` + `sh` |
  | Alpine | `sh` only |
  | Distroless | none |
  | `scratch` | nothing but the app binary |

  Getting a shell in a container:

  ```bash
  kubectl exec -it <pod> -n <namespace> -- sh    # try sh first
  docker exec -it <container> sh
  # no shell at all (distroless)? attach a debug container instead:
  kubectl debug -it <pod> -n <namespace> --image=busybox --target=<container>
  ```

- **`-it` = interactive + tty.** `kubectl exec -it` and SSH give you a new **pts** device.
- **Check the prompt before destructive commands** (`rm`, `kubectl delete`, `terraform destroy`): which user, which host.
- **First commands on a slow server:** `uptime` (load vs. `nproc`), `df -h` (disk full?), `free -h` (`available`, swap).
- **Load on VMs/cloud nodes** can be affected by the host, not only by what runs inside.
- **CPU pressure in Kubernetes:** more CPU demand than the node's cores → CPU throttling and slow apps, even if nothing crashes.
- **`OOMKilled`** = a pod exceeded its memory limit; understanding `used` vs. `available` is the basis for reading memory pressure.
- **Time zones:** logs and servers use UTC — convert local time before correlating events.

---

## 11. Exercises

### Level 1 — Basics

1. Open a terminal with the keyboard and explain every part of the prompt.
   → `mustafa@ubuntu:~$` = user, host, current dir (home), regular user.
2. Type 3 invalid commands and compare the responses.
   → See the `command-not-found` table in [section 2](#2-the-prompt).
3. Run `date`, then recall it with `↑` and change it to `date -u` without retyping. What is the difference?
   → 3 hours (`+03` local vs. UTC).
4. Run `echo hello world`, recall it, use `Ctrl+A` and change `echo` to `printf`. What changes?
   → See [printf lesson](#printf-is-not-echo).

### Level 2 — System information

5. Current load average vs. `nproc`?
   → `0.06` on 4 cores = idle (system had been up 3 minutes).
6. Run `yes > /dev/null` in another tab, wait a minute, check `uptime`, then stop it.
   → Stopped with `Ctrl+C`. Load reached `4.50, 3.14, 1.37` (several copies running) — rising trend.
7. With `df -h`: free space on `/`, usage %, is `/home` separate?
   → 21G free, 43% used, `/home` is **not** separate (no `/home` mount line).
8. With `free -h`: compare `free` and `available`.
   → 2.6Gi vs. 5.8Gi — large gap, because `buff/cache` is reclaimable.

### Level 3 — Mouse and consoles

9. Copy a value using middle-click, then using `Ctrl+Shift+C/V`. ✅
10. Switch to `Ctrl+Alt+F3`, log in, run `tty`, `who`, `free -h`, exit and return.
    → `tty` = `/dev/tty3` (vs. `/dev/pts/N` in GNOME Terminal).
11. `sudo -i`, check the prompt, `whoami`, exit with `Ctrl+D`.
    → `root`, prompt ends with `#`.

### Level 4 — DevOps challenge

12. One-line health report:

    ```bash
    echo "=== Host: $(hostname) ==="; echo "=== Date (UTC) ==="; date -u; echo "=== Uptime ==="; uptime -p; echo "=== Disk ==="; df -h /; echo "=== Memory ==="; free -h
    ```

    - `;` runs the next command **even if the previous one failed** (right choice here — we want the full report).
    - `&&` runs the next command **only if the previous one succeeded**.
    - Next step: turn it into an alias (Chapter 5) and later a script.

13. Why do small container images usually lack `bash`, and what do you try first to get a shell?
    → See [DevOps Connections](#10-devops-connections): try `sh` first.

---

**Next:** Chapter 2 — Navigation (`pwd`, `cd`, `ls`, the filesystem tree).
