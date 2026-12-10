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
