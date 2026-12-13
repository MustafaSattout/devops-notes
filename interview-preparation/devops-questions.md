## Linux Fundamentals & Filesystem

**Q: What's the difference between Linux and a Linux distribution?**
Linux, strictly speaking, is the kernel — the core program managing hardware, memory, and processes. A distribution (Ubuntu, RHEL, Arch) packages that kernel with userland tools: a package manager, init system, shell, and utilities. Same kernel, different tooling and conventions around it.

**Q: Explain the "everything is a file" philosophy in Linux.**
Devices, processes, and kernel data are all exposed through the filesystem interface rather than needing separate APIs. `/dev/sda` represents a disk, `/proc/1234` represents a running process. This lets a small set of tools (`cat`, `read`, `write`) work uniformly across very different kinds of resources.

**Q: What's the difference between `/root` and `/`?**
`/` is the root of the entire filesystem tree — everything lives under it. `/root` is just the home directory of the root user, analogous to `/home/username` for a regular user. Confusing the two is a classic and dangerous mistake, especially with destructive commands.

**Q: Are `/proc` and `/sys` real files on disk?**
No — they're virtual filesystems generated live by the kernel to expose runtime information (running processes, CPU info, kernel parameters). Tools like `top`, `free`, and `ps` read from `/proc` under the hood rather than some separate hidden data source.

**Q: A service is running on a server but you don't know where its config file is. How do you find it, without just guessing the default path?**
Check the running process itself — `ps aux | grep <service>` often shows the exact config path passed at launch (e.g., `-c /etc/nginx/nginx.conf`), which is reliable even if someone moved it from the default. Confirm with the package manager (`dpkg -l` / `rpm -qa`) to see if it's package-managed, and fall back to FHS convention (`/etc/<service>/`) only if the process listing doesn't reveal it.

**Q: Why do `/bin` and `/sbin` exist as separate directories, and why are they often symlinked together on modern systems?**
Historically, `/sbin` held admin/root-privileged commands needed early in boot before `/usr` was mounted, while `/bin` held commands any user needs. Modern distros now mount `/usr` early enough that this split is unnecessary, so `/bin` and `/sbin` are typically just symlinks into `/usr/bin` and `/usr/sbin` — the naming convention survives for familiarity, not technical necessity.

## The Shell & System Health

**Q: What's the difference between a shell and a terminal?**
The shell (bash, sh, zsh) is the program that interprets commands and asks the OS to run them. The terminal emulator is the window that displays text and passes keystrokes to the shell. A real terminal device from the kernel is a `tty` (e.g. `/dev/tty3`); terminal windows, SSH sessions and `kubectl exec -it` get a pseudo-terminal, `pts` (e.g. `/dev/pts/0`).

**Q: The load average is 4.5. Is that high?**
It depends on the number of CPU cores (`nproc`). Load average is the average number of processes running or waiting for the CPU over 1, 5 and 15 minutes. On 4 cores, 4.5 means slightly more work than cores, so some processes are waiting. On 16 cores it would be light. Also compare the three values: if the 1-minute figure is higher than the 15-minute one, load is rising.

**Q: `free -h` shows very little free memory. Is the server running out of RAM?**
Not necessarily. Linux uses idle RAM as disk cache (`buff/cache`), which it gives back when programs need it. The column to watch is `available`, which estimates memory usable by new programs. Real memory pressure shows up as low `available` and growing swap usage.

**Q: Why do many container images not include bash, and how do you get a shell in one?**
Minimal images (Alpine, distroless) drop it to reduce image size and attack surface — a container is meant to run one process, not be a machine to log into. Alpine still has `sh` from BusyBox, so try `kubectl exec -it <pod> -- sh` first. Distroless images have no shell at all; use `kubectl debug` to attach an ephemeral debug container (e.g. busybox) that targets the app container.

**Q: What's the difference between `;` and `&&` when chaining commands?**
`cmd1; cmd2` runs `cmd2` regardless of whether `cmd1` succeeded. `cmd1 && cmd2` runs `cmd2` only if `cmd1` exited successfully. Use `&&` when later steps depend on earlier ones (e.g. build && deploy), and `;` when each step is independent (e.g. collecting a health report).


## Navigation & Paths

**Q: What's the difference between an absolute and a relative path?**
An absolute path starts with `/` and is resolved from the root, so it means the same thing from any directory. A relative path starts with anything else and is resolved from the current working directory, using `.` (here) and `..` (parent). Absolute paths are preferred in scripts and cron jobs because the working directory at run time isn't guaranteed.

**Q: A nightly cron job runs `cd logs` followed by `rm -f *.log`. What can go wrong?**
cron usually starts jobs in the user's home directory, so `logs` may not be where you expect. Worse, if the `cd` fails the script keeps going and `rm -f *.log` runs in whatever directory it is in, silently (`-f` hides errors). Fix it with an absolute path and a guard (`cd /var/app/logs || exit 1`), or skip `cd` entirely (`rm -f /var/app/logs/*.log`), and use `set -euo pipefail` in real scripts.

**Q: Why are files like `~/.kube/config` and `~/.ssh` hidden? Does that make them secure?**
The leading dot is a tidiness convention: tool settings are kept out of the default `ls` output so the home directory shows the user's own files. It provides no security — `ls -a` shows them. Protection comes from file permissions; a kubeconfig or private SSH key should be readable only by its owner (`chmod 600`), because it grants access to the cluster or servers.

**Q: `cd /bin` followed by `pwd` prints `/bin`, but `pwd -P` prints `/usr/bin`. Why?**
On modern distributions `/bin` is a symbolic link to `/usr/bin`. Plain `pwd` shows the logical path (the route you took), while `pwd -P` resolves symlinks and shows the physical location. `readlink -f` does the same for any path, which helps when configs or mounted files turn out to be links.

**Q: Code works on a developer's Mac but fails in the Linux CI build with "file not found". What's a likely cause?**
Case sensitivity. macOS and Windows filesystems are case-insensitive by default, while Linux is case-sensitive, so `import Config` finds `config` locally but not on Linux. A related trap: renaming a file only by case on Windows isn't detected by Git; use `git mv old New`. Consistent lowercase filenames avoid both problems.
