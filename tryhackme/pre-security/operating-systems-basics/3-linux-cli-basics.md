# Linux CLI Basics

Linux is everywhere in cyber security: servers, security tools, and hacking environments. Before you can defend systems or investigate incidents, you need to be able to move around the OS from the command line.

## What the Terminal Is and Why It Matters

The terminal is a text-based interface for controlling a Linux system. You type commands that tell the computer exactly what to do. Security professionals use it because:
- It's faster than clicking around
- It gives more control
- Many security tools only run in the terminal

Room scenario: first day as an IT Support Engineer on a Cyber Operations Support Team. The supervisor left a note, and the job is to find and follow clues using the terminal.

## Navigation Commands

| Command | What it does |
|---|---|
| `pwd` | Print working directory: shows the folder you're currently in |
| `ls` | List the contents of the current directory |
| `ls -l` | Long listing: permissions, owner, size, dates |
| `ls -al` | Long listing including hidden files |
| `cd <directory>` | Change into a directory (example: `cd Documents`) |
| `cd ..` | Go back up one level |
| `find <start> -name <file>` | Search for a file by name starting from a location |
| `cat <file>` | Print the contents of a file |

Example prompt and output:

```
ubuntu@tryhackme:~$ pwd
/home/ubuntu
```

The `~` in the prompt means your home directory.

### Hidden files

Hidden files aren't secret. Their names start with a dot (`.`) and Linux hides them by default. `ls -al` shows them. (`.` is the current directory and `..` is the parent directory.)

### Reading `ls -l` output

Example line: `drwxr-xr-x 2 ubuntu ubuntu 4096 Feb 27 2022 Desktop`
- The first character is the type: `d` means directory, `-` means a regular file
- The next nine characters are permissions (read, write, execute) for owner, group, and others
- Then link count, owner, group, size in bytes, date, and name

(That breakdown goes slightly beyond the room, which says only that the output shows permissions, sizes, and dates. Permissions come up in later rooms.)

### Finding files

`find ~ -name mission_brief.txt` searches the whole home directory for a file by name and prints the full path if found. It can take a moment because it checks every folder. Once you have the path, `cd` into the folder (leave off the file name), run `ls` to confirm the file is there, then `cat` it.

## System Information Commands

| Command | What it shows |
|---|---|
| `whoami` | The username you're logged in as |
| `uname` | Just the OS name (Linux) |
| `uname -a` | Full system info line: kernel, hostname, architecture |
| `df -h` | Disk space in human-readable sizes (the `-h` means human readable, so 2G instead of raw bytes) |
| `cat /etc/os-release` | Details about the Linux distribution |

### Reading `uname -a`

- `Linux`: the system runs the Linux kernel
- Second field: the hostname (the computer's name)
- Third field: the kernel version
- `x86_64`: the hardware platform (64-bit)
- `GNU/Linux`: the OS type (Linux kernel plus GNU tools)

### Reading `df -h`

- Columns: Filesystem, Size, Used, Avail, Use%, Mounted on
- `/dev/root` is the main disk of the system
- `tmpfs` entries are temporary filesystems stored in **RAM**, not on the physical disk
- `/dev/shm` is a shared memory area

Checking disk space matters in real work, especially before running tools or analyzing logs.

### The `/etc` directory and `os-release`

Linux keeps configuration and informational files in `/etc`. `cat /etc/os-release` shows the distribution name, version, and codename, and it's often clearer than what `uname` gives you. Almost every Linux system has it.

## Skills Built in This Room

- Navigate the Linux filesystem
- Search for files
- Inspect system information
- Read important configuration files
- Follow clues and complete missions in a Linux environment

These are the building blocks for what comes later: file permissions, users and groups, processes, package management, and real security tooling.

## Connects to Earlier Notes

- This is the CLI side of the GUI vs CLI comparison from the Operating Systems intro room.
- `/etc/os-release` and `uname` tie to the distribution idea from that room (Ubuntu is a Linux distribution).
- `tmpfs` living in RAM ties to memory management from that room.

## Hands-On (my own findings, to fill in)

Add my own results from the lab here after running the commands myself: the commands I ran, what they printed, and anything that surprised me.
