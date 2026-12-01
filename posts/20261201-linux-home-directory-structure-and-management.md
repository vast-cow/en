---
title: "Linux home directory structure and management"
description: "In a Linux home directory, there are hidden directories that store settings, data, and caches, of which .config, .local, and .cache are particularly important."
pubDatetime: 2026-12-01T15:08:00+09:00
---
## 1. Overall Structure of the Home Directory

In addition to regular files, the Linux home directory (`/home/username/`, abbreviated as `~`) contains hidden directories that store application settings, data, caches, and more.

The three most important ones are `.config`, `.local`, and `.cache`.

```text
/home/user/
├── Desktop/
├── Documents/
├── Downloads/
├── Pictures/
│
├── .config/          # Application settings
├── .cache/           # Regenerable cache
├── .local/
│   ├── bin/          # User-specific executables
│   ├── share/        # Application data
│   ├── state/        # History, logs, and state
│   └── lib/          # User-specific libraries
│
├── .ssh/             # SSH keys and settings
├── .gnupg/           # GPG keys and settings
├── .mozilla/         # Firefox-related data
├── .bashrc           # Bash settings
├── .bash_history     # Command history
├── .profile          # Login-time settings
└── .gitconfig        # Git settings
```

Files and directories prefixed with a "." are treated as hidden files.

Command to display files including hidden ones:

```bash
ls -la ~
```

## 2. Roles of the Main Directories

| Directory | Purpose | Safety of Deletion |
|---|---|---|
| ~/.config | Application settings | Generally keep |
| ~/.cache | Temporary cache | Relatively safe |
| ~/.local/share | Persistent application data | Caution required |
| ~/.local/state | History, logs, and state | Depends on usage |
| ~/.local/bin | Executables | Caution required |
| ~/.local/lib | Libraries | Caution required |

The basic concept is to store settings, actual data, and temporary data in separate locations.

## 3. .config — Application Settings

Stores settings that the user modifies, such as application behavior and appearance.

```text
~/.config/
├── autostart/        # Auto-start settings at login
├── systemd/user/     # Per-user service settings
├── nvim/             # Neovim settings
├── fish/             # Fish shell settings
├── Code/             # VS Code-related settings and data
├── gtk-3.0/          # GTK settings
└── user-dirs.dirs    # Settings for locations such as Documents
```

Characteristics:

- Settings often remain even after reinstalling the application
- Important when migrating an environment to another PC
- High backup priority
- Deleting may reset settings to defaults

## 4. .local — User-Specific Software and Data

.local is an area that stores files used by individual users rather than the system as a whole.

### 4.1 .local/bin

Stores user-specific commands and executables.

```text
~/.local/bin/
├── my-script
├── pipx
├── poetry
├── uv
└── black
```

Used when installing commands without administrator privileges (sudo).

If it is not registered in PATH, add the following to the shell configuration file (`.bashrc`, `.zshrc`, etc.).

```bash
export PATH="$HOME/.local/bin:$PATH"
```

Checking PATH:

```bash
echo "$PATH"
```

Checking where a command actually resides:

```bash
command -v uv
```

### 4.2 .local/share

Stores data that applications use on an ongoing basis.

```text
~/.local/share/
├── applications/    # Application launch menu
├── fonts/           # User-specific fonts
├── icons/           # Icons
├── Trash/           # Trash
├── flatpak/         # Per-user Flatpak installations
├── Steam/           # Steam-related data
├── keyrings/        # Authentication information, etc.
└── nvim/            # Neovim plugins, etc.
```

Characteristics:

- Stores persistent data
- May contain application binaries
- Contains important user-specific data
- Unlike cache, should not be deleted carelessly

### 4.3 .local/state

Stores state that should be retained even after applications are closed.

```text
~/.local/state/
├── nvim/
│   ├── log
│   ├── swap/
│   └── undo/
└── other applications/
```

Main contents stored:

- Operation history
- Logs
- Previous working state
- Window layouts
- Edit history
- Session information

The difference from `.local/share` is that while migration to another PC is relatively less necessary, this location stores data you want to keep during regular use.

### 4.4 .local/lib

Stores libraries installed on a per-user basis.

```text
~/.local/lib/
└── python3.12/
    └── site-packages/
```

Per-user Python packages are a typical example.

## 5. .cache — Regenerable Data

Used to improve processing speed and avoid re-fetching the same data.

```text
~/.cache/
├── thumbnails/       # Image thumbnails
├── pip/              # Python package cache
├── mozilla/          # Firefox cache
├── google-chrome/    # Chrome cache
├── huggingface/      # Cache for AI models, etc.
└── fontconfig/       # Font information cache
```

Characteristics:

- In principle, regenerable
- Deleting usually does not lose settings or persistent data
- Processing speed may temporarily decrease after deletion
- A candidate for cleanup when disk space is low
- Backup is generally not required

However, large data such as AI models may also be included, and deleting them can require significant time to re-download.

When deleting, it is safe to close the target application first.

## 6. Differences Between Settings, Data, State, and Cache

Role division using a text editor as an example:

```text
Text editor
    │
    ├── ~/.config/
    │   ├── Color scheme settings
    │   ├── Key bindings
    │   └── Editor behavior settings
    │
    ├── ~/.local/share/
    │   ├── Plugins
    │   ├── Dictionaries
    │   └── Persistent data
    │
    ├── ~/.local/state/
    │   ├── Edit history
    │   ├── Operation logs
    │   └── Previous working state
    │
    └── ~/.cache/
        ├── Indexes
        ├── Temporary computation results
        └── Data for acceleration
```

| Category | Reason for storage | If lost |
|---|---|---|
| Config | Maintain preference settings | Settings are reset |
| Data | Keep necessary data | Features and data are lost |
| State | Continue previous work | History and working state are lost |
| Cache | Speed up processing | Regeneration becomes necessary |

## 7. XDG Base Directory Specification

Behind these directory structures lies the "XDG Base Directory Specification," a common standard defined by freedesktop.org.

Its purpose is to prevent storage locations from differing arbitrarily from application to application.

### 7.1 Environment Variables and Default Storage Locations

| Environment Variable | Default Storage Location |
|---|---|
| XDG_CONFIG_HOME | ~/.config |
| XDG_DATA_HOME | ~/.local/share |
| XDG_STATE_HOME | ~/.local/state |
| XDG_CACHE_HOME | ~/.cache |
| XDG_RUNTIME_DIR | Typically /run/user/1000, etc. |
| XDG_CONFIG_DIRS | /etc/xdg |
| XDG_DATA_DIRS | /usr/local/share:/usr/share |

### 7.2 Setting Environment Variables

By changing the environment variables, you can change the storage location of applications that comply with the XDG specification.

```bash
export XDG_CONFIG_HOME="$HOME/.config"
export XDG_DATA_HOME="$HOME/.local/share"
export XDG_STATE_HOME="$HOME/.local/state"
export XDG_CACHE_HOME="$HOME/.cache"
```

Since these are the default values, there is normally no need to set them explicitly.

To check the currently set XDG-related environment variables:

```bash
env | grep '^XDG_'
```

Even if the environment variables are not set, compliant applications will in principle use the specification's default values.

### 7.3 XDG_RUNTIME_DIR

Stores temporary files needed during a login session.

```text
/run/user/1000/
├── bus
├── pipewire-0
├── pulse/
├── systemd/
└── other sockets
```

Main uses:

- UNIX domain sockets
- Inter-process communication
- Session-related data
- Temporary files needed at runtime

This is normally set by the login management mechanism.

Official specification:
https://specifications.freedesktop.org/basedir/

## 8. Correspondence with System-Wide Directories

Comparing Linux's root directory with the home directory makes the structure easier to understand.

| Purpose | System-wide | User-specific |
|---|---|---|
| Executables | /usr/bin | ~/.local/bin |
| Settings | /etc | ~/.config |
| Libraries | /usr/lib | ~/.local/lib |
| Data | /usr/share, /var/lib | ~/.local/share |
| Cache | /var/cache | ~/.cache |
| State and logs | /var/lib, /var/log | ~/.local/state |
| Runtime data | /run | /run/user/UID |

Conceptual correspondence:

```text
System-wide              User-specific

/usr/bin          <-->   ~/.local/bin
/usr/lib          <-->   ~/.local/lib
/usr/share        <-->   ~/.local/share
/etc              <-->   ~/.config
/var/lib          <-->   ~/.local/share
/var/log          <-->   ~/.local/state
/var/cache        <-->   ~/.cache
/run              <-->   /run/user/UID
```

It is not an exact one-to-one correspondence in terms of roles, but it is easier to understand if you think of the home directory as containing a user-specific file hierarchy.

## 9. Other Notable Hidden Directories

Some software does not follow the XDG specification and creates its own directories directly under the home directory.

| Directory | Purpose |
|---|---|
| ~/.ssh | SSH private keys and connection settings |
| ~/.gnupg | GPG encryption keys |
| ~/.mozilla | Firefox profiles, etc. |
| ~/.docker | Docker settings and authentication information |
| ~/.kube | Kubernetes connection settings |
| ~/.aws | AWS settings and authentication information |
| ~/.npm | npm cache, etc. |
| ~/.cargo | Rust packages and commands |
| ~/.rustup | Rust toolchains |
| ~/.venv | Python virtual environment (optional) |
| ~/.vscode | VS Code extensions, etc. |
| ~/.var/app | Flatpak application user data |
| ~/snap | Snap application user data |

Manually moving these to `.config` or `.local` may cause applications to malfunction.

## 10. Checking and Cleaning Up Disk Space

### 10.1 Checking the total size of the home directory

```bash
du -h --max-depth=1 ~ 2>/dev/null | sort -hr
```

### 10.2 Checking the size of the main hidden directories

```bash
du -sh ~/.config ~/.cache ~/.local
```

### 10.3 Checking the breakdown of .local

```bash
du -h --max-depth=1 ~/.local | sort -hr
```

### 10.4 Checking the breakdown of .local/share

```bash
du -h --max-depth=1 ~/.local/share | sort -hr
```

### 10.5 Checking the breakdown of .cache

```bash
du -h --max-depth=1 ~/.cache | sort -hr
```

### 10.6 Checking the available space on the entire filesystem

```bash
df -h
```

If disk space is low, it is recommended to first check `.cache` for unneeded items and clean them up individually.

If an application provides a dedicated cache-clearing command, prefer using that.

Examples:

```bash
# Check pip cache
pip cache info

# Clear pip cache
pip cache purge

# Clear uv cache
uv cache clean
```

## 11. Backup Priorities

| Target | Priority |
|---|---|
| Documents, photos, and source code you created yourself | Most important |
| ~/.ssh, ~/.gnupg | Most important, store encrypted |
| ~/.config | High |
| ~/.local/share | High, depending on contents |
| .bashrc, .gitconfig, etc. | High |
| ~/.local/bin | High if it contains your own scripts |
| ~/.local/state | Medium to low |
| ~/.local/lib | Low if reinstallable |
| ~/.cache | Generally not needed |

Note that configuration directories may also contain authentication information, so be careful not to publish them directly to GitHub or similar services.

## 12. Summary

```text
~/.config
    How it behaves
    └── Settings

~/.local/share
    What it uses
    └── Persistent data

~/.local/state
    How it was used last time
    └── State, history, and logs

~/.local/bin
    What it executes
    └── Commands and executables

~/.local/lib
    What it uses at runtime
    └── Libraries

~/.cache
    How it accelerates
    └── Regenerable data
```

Memory aids:

- config = Configuration (settings)
- local  = Local user (user-specific)
- share  = Data (persistent data)
- state  = State (state and history)
- bin    = Binary (executables)
- lib    = Library (libraries)
- cache  = Cache (regenerable data)

The above is an organization based on typical Linux environments and the XDG specification.

Although exceptions exist depending on the distribution and application, understanding this division of roles makes the following tasks easier:

- Managing a Linux environment
- Migrating environments to another PC
- Backup and restoration
- Installing and managing software
- Cleaning up disk space
- Troubleshooting applications
