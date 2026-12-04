# Windows Basics

Windows is the most widely used desktop OS. It started as a GUI on top of MS-DOS (a black screen where you typed commands). Windows 1.0 came out in 1985 and added windows, menus, and mouse controls. Over time it grew from a shell on top of DOS into a complete operating system.

Room scenario: first day as a new employee at TryHatMe on a **Windows Server 2019** workstation. Newer Windows versions look slightly different, but the core concepts are the same.

## Logging In and Authentication

You must authenticate (prove your identity) before reaching the desktop. Windows asks for a password, PIN, or another verification method. Your account determines your permissions for files, settings, and system functions.

Account types:
- **Guest:** restricted, temporary access, minimal permissions, can't change system settings
- **Standard:** everyday tasks (run apps, change personal settings), no system-wide changes
- **Administrator:** full control (install software, change configuration, manage users)

The lab logs you in as Administrator automatically so you can explore without restrictions.

## The Windows Desktop

Airport analogy: the login screen is security, and the desktop is the terminal that everything else branches out from.

Two main areas:
- **Desktop:** main workspace where files, folders, and shortcuts live
- **Taskbar:** control strip for apps, system tools, settings, and notifications

Parts of the desktop and taskbar:
- Desktop icons (Recycle Bin, folders, shortcuts), fully customizable
- Start menu
- Search (find apps, files, folders, settings by keyword)
- Task View (see all open windows and switch between them)
- Pinned applications and folders
- Network and audio settings
- Date and time (opens a calendar)
- Notifications

## Start Menu

Opened with the Windows icon at the bottom left of the taskbar. It's the "departure board": it shows what's available (apps, files, folders, settings) and holds the power options (log out, restart, power off).

## Built-in Tools

Windows ships with tools available right away through the Start menu and search: **Notepad** (text files), **File Explorer** (navigate and manage files), Calculator, Paint. Airport analogy: the amenities already in the terminal.

## Getting System Information

The **Settings** app has an **About your PC** section with security, device, and OS information. Use it to learn what machine you're working with.

## File Exploration and Management

Windows uses a **hierarchical folder structure**: folders can contain other folders and files. Common top-level locations are Desktop, Documents, and Downloads, with subfolders grouping related files.

File Explorer is the directory and floor map of the terminal. Clicking the folder name shows the full path, for example: `C:\Users\Administrator\Desktop\TryHatMe Onboarding`. File Explorer also has options for viewing, sharing, and editing, plus a built-in search.

## Updating Applications

Updates often include security patches, performance improvements, and bug fixes, so keeping things updated matters for security and stability.

- **Windows Update:** built-in tool (in Settings) that keeps the OS, some native apps, and security features up to date; may install updates automatically depending on configuration
- **Built-in apps:** may update automatically in the background
- **Third-party apps:** often have their own update mechanism, may prompt on launch, or may need a manual check or new installer

## Installing Applications

- **Microsoft Store:** curated, safer option (not available by default on Windows Server)
- **From the internet:** download an installer from a trusted vendor's site, usually `.exe` or `.msi`, then follow the install steps

Airport analogy: updating is changing a flight, installing is scheduling a new flight, removing is canceling a booking.

## Uninstalling Applications

Four ways:
- Microsoft Store (for apps installed from it)
- **Add or remove programs** in system settings
- **Uninstall a program** in the Control Panel
- The application's own built-in uninstaller

## Settings and Control Panel

- **Windows Settings:** modern, centralized place for system, device, personalization, and security settings
- **Control Panel:** legacy interface for older configuration tools still needed for some administrative tasks

Between them you can manage display, audio, user accounts, apps, network, accessibility, and security.

## Task Manager

Monitors the system in real time: running apps, background processes, CPU and memory use. Five tabs:
1. **Processes:** running apps and background processes with resource usage
2. **Performance:** graphs for CPU, memory, network
3. **Users:** logged-in users and their resource usage
4. **Details:** technical view of processes, including process IDs (PIDs)
5. **Services:** Windows services and whether they're running or stopped

## Native Windows Security

Built-in protections, enabled by default, against malware, unsafe apps, and unauthorized network access.

**Windows Security app** (central dashboard), four sections:
- **Virus & threat protection:** detects and removes malware with real-time protection and custom scans
- **Firewall & network protection:** controls incoming and outgoing traffic
- **App & browser control:** protects against unsafe apps, files, and websites
- **Device security:** hardware-based protections

Running a custom scan: Virus & threat protection > Scan options > Custom scan > Scan now > pick the target folder. The scan in the room found a safe test file, showing how Windows detects threats. "See details" shows what it found.

**Windows Defender Firewall** monitors connections and applies rules that allow or deny them. It works by network profile:
- **Domain:** system is on an organization's domain network
- **Private:** trusted networks (home or lab)
- **Public:** untrusted networks (public Wi-Fi)

Advanced settings show inbound, outbound, and connection rules, with details per rule (name, group, profile, status, action), and let you create new rules or filter the view.

## Key Terminology

- **Desktop:** main workspace for files, folders, shortcuts
- **Taskbar:** control strip for apps, tools, settings, notifications
- **Start menu:** main way to reach apps, settings, power options
- **Search:** quick lookup for apps, settings, files
- **File Explorer:** browse, manage, and organize files and folders
- **Windows Update:** keeps OS, native apps, and security features current
- **Microsoft Store:** native app for installing trusted applications
- **Windows Settings:** centralized configuration
- **Control Panel:** legacy configuration interface
- **Task Manager:** real-time system monitoring
- **Windows Security:** dashboard for built-in security tools
- **Windows Defender Firewall:** blocks unauthorized network traffic

## Connects to Earlier Notes

Authentication, permissions, and user management here are the OS security duties from the Operating Systems intro room. The account types are the practical version of "permissions control what each user can do."

## Hands-On (my own findings, to fill in)

Add what I found in the lab (About your PC details, the installer, the scan results) after doing it myself.
