# Chapter 2 — Navigation

> **Book:** *The Linux Command Line* (3rd ed.) — William Shotts
> **Practice environment:** Ubuntu (VirtualBox VM), bash

---

## Table of Contents

1. [The Filesystem Tree](#1-the-filesystem-tree)
2. [The Current Working Directory — `pwd`](#2-the-current-working-directory--pwd)
3. [Listing Contents — `ls`](#3-listing-contents--ls)
4. [Changing Directory — `cd`](#4-changing-directory--cd)
5. [Absolute vs. Relative Paths](#5-absolute-vs-relative-paths)
6. [`cd` Shortcuts](#6-cd-shortcuts)
7. [Facts About Filenames](#7-facts-about-filenames)
8. [Symlinks in the Tree: Logical vs. Physical Path](#8-symlinks-in-the-tree-logical-vs-physical-path)
9. [Lessons Learned (Mistakes I Made)](#9-lessons-learned-mistakes-i-made)
10. [DevOps Connections](#10-devops-connections)
11. [Exercises](#11-exercises)

---

## 1. The Filesystem Tree

Linux organizes files **hierarchically**: directories inside directories, like an upside-down tree with the root at the top.

```
/                      <- root directory
├── bin -> usr/bin     (symlink)
├── etc
│   └── apt
├── home
│   └── mustafa        <- home directory
│       ├── Documents
│       └── Downloads
├── tmp
├── usr
│   ├── bin
│   └── share
└── var
    └── log
```

| Windows | Linux |
|---|---|
| One tree per drive (`C:\`, `D:\`) | **One single tree**, no matter how many drives |
| A new drive gets a letter | A new drive is **mounted** on a directory in the tree |

The `Mounted on` column of `df -h` (Chapter 1) shows exactly this: every disk and virtual filesystem is attached somewhere under `/`.

```bash
sudo apt install tree   # if missing
tree -L 1 /             # first level under the root
tree -L 2 ~             # two levels under home
```

---

## 2. The Current Working Directory — `pwd`

At any moment you are standing **inside one directory** — the *current working directory*.

```bash
pwd       # Print Working Directory
# /home/mustafa
```

- Every new terminal starts in your **home directory**.
- Home is the main place a regular user can write files (plus `/tmp`).

```bash
touch /etc/test.txt   # Permission denied
touch ~/test.txt      # works
rm ~/test.txt
```

---

## 3. Listing Contents — `ls`

```bash
ls            # contents of the current directory
ls /usr       # contents of any directory, without going there
ls ~ /tmp     # several directories at once
ls -a         # include hidden files
ls -l         # long format (permissions, size, date)
ls -la        # both
ls -d apt     # list the directory itself, not its contents (handy existence check)
```

(`ls` gets a full chapter of its own in Chapter 3.)

---

## 4. Changing Directory — `cd`

`cd <pathname>` — a **pathname** is the route along the branches of the tree to the target.

```bash
cd /usr/bin
pwd        # /usr/bin
```

The prompt updates to show where you are: `mustafa@ubuntu:/usr/bin$`.

---

## 5. Absolute vs. Relative Paths

### The one rule

> **Look at the first character.**
> Starts with `/` → **absolute** → start walking from the root.
> Anything else → **relative** → start walking from where you are now (`pwd`).

Analogy: an absolute path is a **full postal address** (works for anyone, anywhere). A relative path is **directions** like "go out, turn right" (only works if you're standing in the right spot).

| | Absolute | Relative |
|---|---|---|
| Starts with | `/` | anything else (`name`, `.`, `..`) |
| Starting point | the root `/` | the current directory |
| Works from anywhere? | ✅ | ❌ depends on where you are |
| Example | `cd /usr/share` | `cd share`, `cd ../share` |

### Special notations

| Symbol | Meaning |
|---|---|
| `.` | the current directory (does nothing — "stay here") |
| `..` | the parent directory (one level up) |
| `~` | your home directory — expanded by the shell to `/home/<user>`, so `~/x` behaves like an absolute path |

```bash
echo ~/Documents     # /home/mustafa/Documents
```

### Same target, two ways

From `/home/mustafa` to `/usr/share`:

```bash
cd /usr/share          # absolute
cd ../../usr/share     # relative: up to /home, up to /, then down
```

**Rule of thumb:** the number of `..` = the number of levels you need to climb. If you don't know it, run `pwd` and count the names — or just use the absolute path.

### Resolving a relative path step by step

Walk the path **piece by piece, left to right**, and keep the full location at each step.

`cd ./Documents/../Downloads` from `/home/mustafa`:

| Piece | Action | Now at |
|---|---|---|
| (start) | | `/home/mustafa` |
| `.` | stay | `/home/mustafa` |
| `Documents` | go in | `/home/mustafa/Documents` |
| `..` | go up one level | `/home/mustafa` |
| `Downloads` | go in | `/home/mustafa/Downloads` |

`cd ../../etc/./apt` from `/home/mustafa`:

| Piece | Action | Now at |
|---|---|---|
| (start) | | `/home/mustafa` |
| `..` | up | `/home` |
| `..` | up | `/` |
| `etc` | go in | `/etc` |
| `.` | stay | `/etc` |
| `apt` | go in | `/etc/apt` |

Note: `..` at the root stays at `/` — there is nothing above the root.

### Which one to use?

| Situation | Use | Why |
|---|---|---|
| Target is close (1–2 levels) | relative | shortest (`cd ..`, `cd ../logs`) |
| Target is far or on another branch | absolute | shorter and clearer (`cd /var/log` beats `cd ../../var/log`) |
| Scripts and cron jobs | **absolute** | the script may run from any directory |
| Dockerfile | `WORKDIR` absolute, then relative is safe | `WORKDIR /app` fixes the starting point |

---

## 6. `cd` Shortcuts

| Shortcut | Result |
|---|---|
| `cd` | go to your home directory |
| `cd ~` | same |
| `cd -` | go back to the **previous** directory (prints it) |
| `cd ~user` | go to `user`'s home directory |
| `cd ..` / `cd ../..` | up one / two levels |

**Tab completion** (covered in Chapter 8, worth using from day one): type part of a name and press `Tab`; press it twice to list options. Faster and prevents typos.

---

## 7. Facts About Filenames

### Names starting with `.` are hidden

```bash
ls ~       # hidden files not shown
ls -a ~    # .bashrc, .profile, .bash_history, .ssh, .cache, .config ...
```

| File | Role |
|---|---|
| `.profile` | runs once at **login**; sets environment variables such as `PATH` (on Ubuntu it also loads `.bashrc`) |
| `.bashrc` | runs for **every new interactive terminal**; aliases, prompt, history settings |
| `.bash_history` | saved command history |
| `.ssh/` | SSH keys, `known_hosts`, `authorized_keys`, `config` |
| `.config/` | modern shared location for app settings (XDG standard) |

**Why hide them?** It's a **tidiness convention**, not security: programs keep their settings in dot-files so the home directory shows only *your* files. Anyone can see them with `ls -a`.

**What actually protects them is permissions** (Chapter 9):

```bash
ls -la ~/.ssh
# -rw------- ... id_ed25519       <- private key: owner only (600)
# -rw-r--r-- ... id_ed25519.pub   <- public key: readable by all, which is fine
```

> ⚠️ A private key (no `.pub`) is like a password: never share it, never commit it.

### Names are case sensitive

```bash
touch Report report
ls        # Report  report   <- two different files
```

Windows (NTFS/FAT32) and macOS are **case-insensitive by default**: they treat `Report` and `report` as the same file, so copying both makes one overwrite the other.

### No concept of file extensions

`report`, `report.txt` and `report.jpg` are all just names to Linux; the content determines the type (the `file` command, Chapter 3). Some applications do care about extensions.

### Don't put spaces in filenames

Use only letters, digits, `.`, `-` and `_`.

```bash
mkdir "devops notes"
cd devops notes       # bash: cd: too many arguments
cd "devops notes"     # works — double quotes
cd 'devops notes'     # works — single quotes
cd devops\ notes      # works — backslash escapes the space
rmdir "devops notes"  # rmdir only removes EMPTY directories
```

The shell splits a command line on spaces, so `cd` received two arguments (`devops`, `notes`) and accepts only one.

Double vs. single quotes (detail in Chapter 7):

```bash
echo "Home is $HOME"   # Home is /home/mustafa  <- variables expanded
echo 'Home is $HOME'   # Home is $HOME          <- everything literal
```

---

## 8. Symlinks in the Tree: Logical vs. Physical Path

On modern Ubuntu, `/bin` is not a real directory — it's a **symbolic link** to `/usr/bin`.

```bash
cd /bin
pwd           # /bin      <- logical path: the route you took
pwd -P        # /usr/bin  <- physical path: where you really are
ls -l / | grep bin
# lrwxrwxrwx ... bin -> usr/bin
readlink -f /bin
# /usr/bin
```

| Command | Shows |
|---|---|
| `pwd` | **logical** path (follows what you typed) |
| `pwd -P` | **physical** path (symlinks resolved) |
| `readlink -f <path>` | the final target of a path |

(Links are covered in depth in Chapters 3 and 4.)

---

## 9. Lessons Learned (Mistakes I Made)

### Reporting only the last piece of the path

For `cd ./Documents/../Downloads` I answered `/Downloads`, and for `cd ../../etc/./apt` I answered `/apt`.
The final location is the **whole path you walked**, not the last name: `/home/mustafa/Downloads` and `/etc/apt`.

- `..` climbs **one** level — not back to the root.
- `.` does nothing — it doesn't remove the previous piece.
- Fix: walk it with a table (piece → now at) until it becomes automatic.

### Every exercise starts from the stated directory

Asked for the shortest command from `/usr/share/doc` to `/usr`, I answered `cd ..` because I solved the items one after another. From `/usr/share/doc` it's `cd ../..`.

### `cd /bin` "worked" by accident

Asked to reach `/usr/bin`, `cd /bin` landed in the right place only because `/bin` is a symlink on Ubuntu — `pwd` still shows `/bin`. Use the real path: `cd /usr/bin`.

### Shortest is not always relative

Asked for the shortest *relative* path from `/etc/apt` to `/var/log`, I used `cd /var/log`. The relative answer is `cd ../../var/log` — but the absolute one is actually shorter, because `/etc` and `/var` are different branches.

---

## 10. DevOps Connections

- **Mounts in Kubernetes:** a ConfigMap or Secret mounted at `/etc/config` is attached to the container's single tree exactly like a disk on `/` — the app just reads a directory. Mounted ConfigMap/Secret files are exposed through symlinks, so `pwd -P` / `readlink -f` help when something looks odd.
- **Symlinks everywhere:** e.g. nginx `sites-enabled/` entries are links to `sites-available/`.
- **Absolute paths in scripts and cron.** cron usually runs jobs from the user's home directory, so relative paths point somewhere unexpected.
- **A failed `cd` doesn't stop a script:**

  ```bash
  cd logs           # fails if ~/logs doesn't exist...
  rm -f *.log       # ...and this runs in the WRONG directory (-f hides errors)
  ```

  Safer, from good to best:

  ```bash
  cd /var/app/logs || exit 1      # absolute + stop if cd fails
  rm -f *.log

  rm -f /var/app/logs/*.log       # no cd at all
  ```

  Real scripts usually start with `set -euo pipefail` so any failing command stops the script. The same idea applies to CI pipeline steps.

- **`||` vs `&&`:** `a || b` runs `b` only if `a` **failed**; `a && b` runs `b` only if `a` **succeeded**.
- **Dot-files every DevOps engineer touches:** `~/.kube/config`, `~/.ssh/`, `~/.gitconfig`, `~/.docker/config.json`, cloud CLI folders under `~`.
- **Protect `~/.kube/config`:** it holds the cluster address, certificates and tokens — whoever has it controls the cluster with your rights.

  ```bash
  chmod 600 ~/.kube/config
  ```

- **Case sensitivity breaks builds:** code that works on Windows/macOS (`import Config` with a file named `config`) fails on Linux containers and CI agents.
- **Case-only renames in Git on Windows** aren't detected (`core.ignorecase=true`). Use:

  ```bash
  git mv Commands.md commands.md
  ```

  Safest habit: lowercase filenames with `-` or `_`.

---

## 11. Exercises

### Level 1 — Basics

1. Open a new terminal and run `pwd`. Why that result?
   → `/home/mustafa` — every new terminal starts in the home directory.
2. Go to `/usr/share` with an absolute path, then back home with the shortest command.
   → `cd /usr/share`, then `cd`.
3. From home, go to `/usr/share` with a relative path.
   → `cd ../../usr/share` (two levels up to reach `/`).
4. Go to `/var/log`, then `/etc`, then back to `/var/log` without typing its name.
   → `cd -`.

### Level 2 — Paths

5. From `/usr/share/doc`, the shortest command to each target (each one starting from `/usr/share/doc`):

   | Target | Command |
   |---|---|
   | `/usr/share` | `cd ..` |
   | `/usr` | `cd ../..` |
   | `/usr/bin` | `cd ../../bin` or `cd /usr/bin` |
   | `/` | `cd /` |

6. From `/home/mustafa`, the final absolute path:

   | Command | Result |
   |---|---|
   | `cd ../..` | `/` |
   | `cd ./Documents/../Downloads` | `/home/mustafa/Downloads` |
   | `cd ../../etc/./apt` | `/etc/apt` |

7. `cd /bin`, then `pwd` and `pwd -P`. Explain.
   → `/bin` (logical) vs. `/usr/bin` (physical) — `/bin` is a symlink.

### Level 3 — Filenames

8. List hidden files in home and explain three.
   → `.profile`, `.bashrc`, `.ssh/` — see [section 7](#7-facts-about-filenames).
9. Create `Report` and `report`. What would happen on FAT32 / Windows?
   → Two files on Linux; one overwrites the other on case-insensitive filesystems.
10. Create `devops notes`, enter it two ways, delete it. What does `cd devops notes` do?
    → Quotes (`"..."` / `'...'`) or `\ `; without them: `too many arguments`.

### Level 4 — DevOps challenge

11. Exploration without going home, `pwd` after each step:

    ```bash
    cd /etc
    ls -d apt            # check it exists
    cd apt               # relative
    cd ../../var/log     # relative (cd /var/log is shorter)
    cd -                 # back to /etc/apt in 4 characters
    ```

12. What can go wrong with a nightly cron script running `cd logs; rm -f *.log`?
    → Relative path depends on where cron runs it, and a failed `cd` lets `rm` run in the wrong directory. See [DevOps Connections](#10-devops-connections).
13. Why is the kubectl config at `~/.kube/config` (hidden)?
    → Dot-files keep tool settings out of sight (tidiness convention). Hidden ≠ secure — protection comes from permissions (`chmod 600`).

---

**Next:** Chapter 3 — Exploring the System (`ls` in depth, `file`, `less`, a tour of the filesystem, links).
