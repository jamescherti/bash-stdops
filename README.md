# bash-stdops - A collection of Bash helper scripts that facilitate operations
![License](https://img.shields.io/github/license/jamescherti/bash-stdops)

- Author: James Cherti <[https://www.jamescherti.com/](https://www.jamescherti.com/)>
- License: GPL 3.0 or later

The **[bash-stdops](https://github.com/jamescherti/bash-stdops)** project is a collection of helpful Bash scripts that simplify various operations, including file searching, text replacement, and content modification.

These scripts integrate directly with Vim and Emacs to automate repetitive development tasks, such as managing Tmux sessions, executing repository-wide text replacements, adjusting file permissions, and safely piping clipboard data into Tmux with an integrated confirmation prompt.

## Install bash-stdops scripts

### System-wide installation

To install `bash-stdops` scripts system-wide, use the following command:
```bash
git clone https://github.com/jamescherti/bash-stdops
cd bash-stdops

sudo ./make.sh install
```

### Alternative installation: Install in your home directory

If you prefer to install the scripts locally in your home directory, you can use the `~/.local/bin` directory. This method avoids requiring administrative privileges and keeps the installation isolated to your user environment.

Use the following command to install the scripts into the `~/.local/bin` directory:

```bash
PREFIX=~/.local ./make.sh install
```

Ensure that `~/.local/bin` is included in your `$PATH` by adding the following line to your `~/.bashrc`:
```
export PATH=$PATH:~/.local/bin
```

## Install dependencies

Instructions for installing dependencies are provided below. Note that not all of these dependencies are mandatory for every script.

### Install dependencies on Debian/Ubuntu based systems

```
# Requirements
sudo apt-get install coreutils parallel ripgrep sed

# Git
sudo apt-get install git

# SSH
sudo apt-get install openssh-client

# Clipboard
sudo apt-get install xclip
```

### Install dependencies on RedHat/CentOS/Fedora based systems

```
# Requirements
sudo dnf install coreutils parallel ripgrep sed git openssh-clients

# Git
sudo dnf install git

# SSH
sudo dnf install openssh-clients

# Clipboard
sudo dnf install xclip
```

### Install dependencies on Gentoo based systems

```
# Requirements
sudo emerge sys-apps/coreutils sys-process/parallel sys-apps/ripgrep sys-apps/sed

# Git
sudo emerge dev-vcs/git

# SSH
sudo emerge net-misc/openssh

# Clipboard
sudo emerge x11-misc/xclip
```

### Install dependencies on Arch Linux based systems

```
# Requirements
sudo pacman -S coreutils parallel ripgrep sed

# Git
sudo pacman -S git

# SSH
sudo pacman -S openssh

# Clipboard
sudo pacman -S xclip
```

## Scripts

### Script category: tmux

#### Script: tmux-cbpaste

The `tmux-cbpaste`: script enables pasting clipboard content into the current `tmux` window. It ensures safety by requiring user confirmation before pasting, preventing accidental insertion of data.

#### Script: tmux-run

This script executes a command in a new `tmux` window, which functions similarly to a tab in other applications.

- If run within an existing `tmux` session, it creates a new window in the same session.
- If run outside of `tmux`, it creates a new window in the first available `tmux` session.
- If the environment variable `TMUX_RUN_SESSION_NAME` is set, the script will create the new window in the specified `tmux` session.

Usage:
```
  tmux-run <command> [args...]
```

Example:
```
tmux-run bash
```

Example 2:
```
tmux-run bash -c htop
```

#### Script: tmux-session

The `tmux-session` script attempts to attach to an existing `tmux` session. If the session does not exist, it creates a new session with that name.

If no session name is provided, it defaults to creating or attaching to a session named "0".

### Script category: files, paths, and strings

#### Script: walk

The `walk` bash script recursively search the specified directory and print the list of file or directory paths to standard output.

#### Script: walk-run

Recursively execute a command on all files listed by the `rg --files` command. For example, to recursively `cat` all text files in `/etc`, use the following command:
```
walk-run /etc cat {}
```

(`{}` is replaced with the path to each file.)

Here is an example of how you can combine `walk-run` and `sed` to replace "Text1" with "Text2" in a Git repository:
```
walk-run /path/to/git-repository/ sed -i -e "s/Text1/Text2/g" {}
```

#### Script: sre

The `sre` script replaces occurrences of a specified string or regular expression pattern with support for exact string matching, regular expressions, and case-insensitive matching. Unlike `sed`, which uses a single argument for replacements, this script allows specifying the text-to-find and text-to-replace as two distinct arguments.

To replace text in the standard input and output the result to the standard output:
```
echo "text-before" | sre "text-before" "text-after"
```

To replace text directly in a file (overwriting the file):
```
sre "text-before" "text-after" file
```

Here are the `sre` options:
```
Usage: sre [-ierdh] <string-before> <string-after>

  -i    Ignore case when comparing files
  -e    Use regular expressions instead of exact strings.
  -r    Use extended regular expressions.
  -d    Show the sed command
  -h    Show this help message and exit
```

Here is an example of how you can combine `walk-run` and `sre` to replace `Text1` with `Text2` in a Git repository:
```
walk-run /path/to/git-repository/ sre Text1 Text2 {}
```

#### Script: git-sre

Execute `sre` at the root directory of a Git repository.

(The `sre` script replaces occurrences of a specified string or regular expression pattern with support for exact string matching, regular expressions, and case-insensitive matching.)

Example usage:
```
git sre TextBefore TextAfter /path/to/git/repo
```

(sre also supports regular expressions.)

#### Scripts: path-tr, path-uppercase, path-lowercase

- `path-tr`: This script processes a given file path, extracts the directory and filename, converts the filename using the specified `tr` options (e.g., to lowercase), and prints the modified full path. Example usage: `path-tr /Path/TO/FILE '[:upper:]' '[:lower:]'` This will convert the filename to lowercase, producing: `/Path/TO/file`.

- `path-uppercase`: This script processes a given file path, extracts the directory and filename, converts the filename to uppercase. Example usage: `path-uppercase /Path/TO/FILE` This will convert the filename to uppercase, producing: `/Path/to/FILE`.

- `path-lowercase`: This script processes a given file path, extracts the directory and filename, converts the filename to lowercase. Example usage: `path-lowercase /Path/TO/FILE`. This will convert the filename to lowercase, producing: `/Path/TO/file`.

#### Script: autoperm

This script sets permissions for files or directories:
- If it's a directory: 755
- If it's a file with a shebang (e.g., "#!/bin/bash"): 755
- If it's a file: 644

Usage:
```
autoperm /path/to/file-or-directory
```

#### Script: path-is

Print the Path to stdout and exit with the code 0 if it is a binary or text file.

Example usage:
``` bash
path-is /Path/TO/FILE binary
path-is /Path/TO/FILE text
```

### Script category: git

#### git-check-gpg

The `git-check-gpg` script validates GPG signatures for all commits in the current branch history.

It iterates through the commit history of the current HEAD and verifies that every single commit has a valid GPG signature.

To optimize performance and handle exceptions, the script caches results:
- Validated commits are cached to skip redundant verification in future runs.
- Unsigned or invalid commits can be interactively ignored, tracking exceptions permanently across runs.

Modes of Operation:
- Non-interactive (Default): Validates history cleanly. If an invalid or missing signature is found, the script outputs the offending commit details to stderr and terminates immediately with exit code 1.
- Interactive (Option -i): Prompts the user upon encountering an unverified commit. Displays the signature metadata alongside the diff, allowing the user to explicitly add the specific commit hash to a permanent ignore list for future runs.

Prerequisites:
- Must be executed inside a Git repository containing at least one commit.
- Requires Git to be configured with access to the appropriate GPG/GSSH keys.

Exit Codes:
- 0: Success: All checked commits have valid GPG signatures (or are explicitly ignored).
- 1: Failure: No commits found, or an unsigned/invalidly signed commit was encountered.

#### git-dcommit

Script to automate common Git commit tasks:
- Automatically add untracked files (prompted),
- Display git diff to the user before committing,
- Commit changes to the Git repository,
- Optionally reuse the previous Git commit message if available.

Usage:
```
./script_name.sh
```

Run this script from within a Git repository to automate adding, reviewing, and committing changes.

#### git-squash

A script to squash new Git commits between the current branch and a specified branch.

```
Usage:
  ./script_name.sh <other-git-branch>
```

Features:
- Compares the current branch with the specified branch.
- Displays a summary of new commits to be squashed.
- Prompts for confirmation if there are more than 4 commits.
- Automatically squashes all new commits into one, retaining the message of
  the first commit.

#### git-default-branch

The git-default-branch script automatically detects and outputs the name of the default branch for the current Git repository, regardless of whether it is named main, master, or a custom branch.

This allows automated workflows and other Git scripts to reliably identify the primary branch of a local repository without requiring manual specification or hardcoded branch names.

Environment variables:

- BSO_GIT_REMOTE: Remote name to use when resolving remote-tracking branches. Defaults to origin.

#### git-is-default-branch

Check whether the current branch is the repository's default branch (e.g., main).

Exit status:

- 0: Current branch is the default branch.
- 1: Current branch is not the default branch (including detached HEAD).
- 2: An error occurred.

#### git-is-same-as-default

Check whether a Git reference points to the same commit as the default branch (e.g., main).

```
git-is-same-as-default
git-is-same-as-default HEAD
git-is-same-as-default develop
git-is-same-as-default origin/develop
```

Exit status:

- 0: Reference points to the same commit as the default branch.
- 1: Reference points to a different commit.
- 2: An error occurred.

#### git-branch-ref

Resolve a branch name to its local or remote-tracking reference.

Usage:
```
git-branch-ref BRANCH
```

Output: Prints the fully qualified Git reference to stdout.

Exit status:

- 0: Reference successfully resolved.
- 1: Reference could not be resolved or an error occurred.
- 2: Invalid command-line arguments.

Environment variables:

- BSO_GIT_REMOTE: Remote name to use when resolving remote-tracking branches. Defaults to origin.

#### git-checkout-default-branch

The git-checkout-default-branch script automatically checks out the default branch of the current Git repository, regardless of its name. It works in repositories where the default branch may be main, master, or any custom branch.

This ensures the local repository is aligned with the remote default branch without requiring manual specification of the branch name.

#### git-prune-branches

Remove local Git branches that have no same-named branch on origin.

By default, the script lists the branches it would delete. Pass --delete to force-delete them locally, including unmerged and never-pushed branches. Branches checked out in any worktree are skipped.

#### git-finder

This script recursively locates all Git repositories starting from a specified directory or the current directory if none is provided.

It first checks for `fd` to perform faster searches; if unavailable, it defaults to `find`.

The script outputs the paths of all discovered Git repositories to standard output.

#### git-finder-exec

The git-finder-exec recursively finds all Git repositories starting from the current directory using the git-finder script.

It then executes the command provided as an argument in the directory of each Git repository.

Example usage:
```
git-finder-exec pwd
```

#### git-ourstheir

This script extracts the 'ours' and 'theirs' versions of a file involved in a Git merge conflict. It is intended to facilitate manual conflict resolution by saving both conflicting versions under distinct filenames ("ours-<FILENAME>" and "theirs-<FILENAME>"). This allows users to inspect and compare the conflicting changes independently of Git's built-in merge tools.

Usage:
```
git-ourstheir <file-in-conflict>
```

#### git-sync-upstream

This script synchronizes the current Git branch with its upstream counterpart and force-pushes the result to the 'origin' remote. It is intended for workflows where a local branch is kept in sync with an upstream source of truth, and the mirror on 'origin' must match upstream exactly.

The script performs the following actions:
1. Verifies that both 'origin' and 'upstream' remotes are defined.
2. Performs a rebase of the current branch onto its upstream equivalent.
3. Displays the diff between the rebased branch and the remote 'origin'.
4. Prompts for confirmation unless run in batch mode.
5. Merges upstream changes with --ff-only and force-pushes to 'origin'.

Intended for use in CI workflows or manual synchronization where upstream is authoritative.

 ```
Usage:
  git-sync-upstream [-h] [-b]
  -h    Show help message and exit
  -b    Run in batch mode (no interactive prompts)
```

#### git-rh

A safe wrapper around 'git reset --hard HEAD' that prevents accidental data loss.

It previews all tracked modifications (staged and unstaged) scheduled to be discarded and requires explicit confirmation before resetting the tree.

Untracked files are left untouched, and no prompt is shown if the working tree has no tracked changes.

Usage:
```
git-rh
```

#### git-ship

Fast-forward merges the current branch into the default branch (e.g., main) and pushes the default branch to the configured remote.

Environment:
- BSO_GIT_REMOTE: Remote to use for default branch operations and pushing. Defaults to origin.

##### Example

When working on the `develop` branch in a repository where `main` is the default branch:

```
$ git checkout develop
$ git commit -am "Implement new feature"
$ git-ship
```

Running `git-ship` will:

1. Verify the working tree is clean.
2. Show the diff between `main` and `develop`.
3. Prompt for confirmation to merge `develop` into `main`.
4. Run: git checkout `main`
5. Run: git merge `develop`
5. Run: git push
6. Run: git checkout `develop`

Note: Before modifying any branches, it verifies that the working tree is clean, displays the full diff, commit log, and diffstat, and prompts for user confirmation.

#### git-author

The git-author script displays the Git user's name and email by retrieving `user.name` and `user.email` from Git configuration.

#### git-ls-files-dates

The `git-ls-files-dates` script lists all tracked files in the current Git repository along with the date of their most recent commit.

The output is sorted chronologically by commit date. Each line contains the last commit date in ISO format followed by the file path.

#### git-is-clean

The git-is-clean Verifies that a Git repository has a clean working tree. It checks for uncommitted modifications, deletions, or untracked files. Exits with status 1 if any uncommitted changes are detected.

#### git-is-pushed

The git-is-pushed script checks if all local commits have been pushed to that remote. Exits with status 1 if there are unpushed commits or if no upstream branch is configured.

### Script category: ssh

#### Script: esa

Esa (Easy SSH Agent) simplifies starting ssh-agent, adding keys with ssh-add, and executing commands using the agent.

Usage:
```
Usage: esa <start|stop|ssh-add|exec>

start: Starts the ssh agent
start: Stop the ssh agent
add: Adds private keys requiring a password with ssh-add
exec: Executes a program using this agent
env: Displays the ssh-agent environment variables
```

#### Script: sshwait

This script repeatedly attempts to check the availability of the SSH server on the host provided as the first argument. It exits with a 0 status upon successfully establishing a connection at least once. Note that it only verifies if the SSH server is reachable and does not provide a shell prompt or execute any commands on the remote host.

Usage:
```
./script_name.sh <host>
```

### X11/Wayland scripts

#### xocrshot

The xocrshot script captures a screenshot using 'scrot', performs optical character recognition (OCR) using 'tesseract' command, and:
- Displays the extracted text in the terminal
- Copies it to the clipboard.

Features:
- Captures a screenshot using the 'scrot' command,
- Performs OCR on the screenshot using Tesseract,
- Displays the extracted text in the terminal,
- Copies the extracted text to the clipboard using 'xclip',
- Provides error handling and cleanup of temporary files,
- Supports notifications using 'notify-send' (if available).

Usage:
``` bash
xocrshot
```

### Script category: Emacs

#### emacs-diff

Compare files in Emacs using emacsclient and ediff (by default).

Usage:
```
emacs-diff [options] <file1> <file2>
```

Options:
```
-v, --verbose         Print the emacsclient commands being executed
-t, --tool NAME       Select the diff tool: "ediff" (default) or "vdiff"
```

Example:
```
emacs-diff file1.txt file2.txt
```

(This will compare `file1.txt` with `file2.txt`)

Notes:
- Requires Emacs to be running as a server via the `(server-start)` function or as an Emacs daemon.
- Paths are automatically converted to absolute paths before comparison.

### Script category: Misc

#### Script: singleton

The `singleton` script functions as a mutual exclusion wrapper. It prevents concurrent executions of the same operation by using a dedicated lockfile.

Usage Example:

```
singleton /var/run/backup.lock /usr/local/bin/backup.sh --verbose
```

The above command prevents concurrent executions of the `/usr/local/bin/backup.sh` script. Running the command a second time while the first instance is active results in an error message and a non-zero exit code, preventing multiple executions:

```
singleton /var/run/backup.lock /usr/local/bin/backup.sh --verbose
```

The second execution outputs the following error message:
```
Error: Another instance of '/usr/local/bin/backup.sh' is running.
```

#### Script: run-interval

Run a command at most once per specified time interval (in seconds).

Usage:

```bash
run-interval <seconds> <timestamp_file> <command...>
```

Note: This is a one-shot wrapper, not a background daemon or scheduler.

Examples 1: Run a backup script at most once per hour (3600 seconds):

```bash
run-interval 3600 ~/.cache/backup.last-run /usr/local/bin/backup
```

Example 2: Update dotfiles in `~/.bashrc` at most once per day (86400 seconds):

```bash
run-interval 86400 ~/.cache/dotfiles-sync.last-run git -C ~/dotfiles pull -q
```

How it works:

* First run: If `<timestamp_file>` does not exist, it creates the file (and any missing parent directories) and runs the command immediately.
* Subsequent runs: Checks the modification time of `<timestamp_file>`. If fewer than `<seconds>` have passed since the last run, it prints `[IGNORED]` and exits with status 0.
* State tracking: The timestamp is updated right before the command starts, meaning failed runs still reset the cooldown timer. When the command runs, its exit status is passed through.
* Concurrency: Uses `<timestamp_file>.lock` to prevent overlapping runs. If another instance is still running, new invocations print `[IGNORED]` and exit with status 0.

#### Script: trimw

Remove trailing slashes, spaces, and tabs from every line, then remove any empty lines at the end of the file. The result is written to standard output by default, or to a specified output file using -o. The input file can be modified in place using -i. Use `-` as FILE to read from standard input.

Usage:
```
trimw [-i] [FILE] [-o OUTPUT]
```

Examples:
```
trimw input.txt
trimw input.txt -o output.txt
trimw input.txt -o input.txt
trimw -i input.txt
trimw -o output.txt
echo "/path/to/file          " | trimw
```

#### Script: haide

The haide script utilizes AIDE (Advanced Intrusion Detection Environment) to monitor the file integrity of the user's home directory, ensuring no files are modified, added, or deleted without the user's knowledge. Key functions handle database setup, integrity checks, and user-approved updates. The script filters non-critical changes, ensuring meaningful alerts while maintaining a secure and reliable monitoring process.

#### Scripts: cbcopy, cbpaste

- `cbcopy`: This script copies the content of stdin to the clipboard.
- `cbpaste`: This script reads the contents of the system clipboard and writes it to stdout.
- `cbwatch`: Monitor the clipboard and display its content when it changes.

#### Script: outonerror

The `outonerror` script redirects the command's output to stderr only if the command fails (non-zero exit code). No output is shown when the command succeeds.

Here is an example of how to use this script: [How to make cron notify the user about a failed command by redirecting its output to stderr only when it fails (non-zero exit code)](https://www.jamescherti.com/cron-email-output-failed-commands-only/).

#### Script: borgmachine

The borgmachine script is an automated profile-based manager for [borg](https://www.borgbackup.org/).

It executes repository backups, retention pruning, and single-file or directory restores using profile configurations located in `~/.borgmachine/profiles/`.

Usage:

```
borgmachine <profile> <command> [args...]
```

Profiles reside in `~/.borgmachine/profiles/`. The file name serves as the profile identifier passed to the CLI.

```bash
mkdir -p ~/.borgmachine/profiles
```

Example: Save the following profile file as `~/.borgmachine/profiles/workstation`:

```bash
# Borgmachine Profile: workstation
# Location: ~/.borgmachine/profiles/workstation

# Target repository path (local path or remote SSH URL)
BORGMACHINE_REPO="/mnt/backup/borg-repo"
# BORGMACHINE_REPO="ssh://user@backup.example.com:22/var/backups/workstation"

# Absolute paths to include in the backup
BORGMACHINE_INCLUDE=(
  /etc
  /root
  /home/user/Documents
)

# Additional flags passed to 'borg create'
BORGMACHINE_CREATE_ARGS=(
  --exclude "$HOME/.config/google-chrome"
  --exclude "$HOME/projects/*/dir"
)

BORGMACHINE_PRUNE_ARGS=(
  --keep-daily 16 \
  --keep-weekly 48 \
  --keep-monthly 12 \
  --keep-yearly 1 \
  --keep-hourly 24 \
  --keep-minutely 2 \
)

BORGMACHINE_ARCHIVE_NAME="backup"

# Optional script or binary to execute before any Borg operation
# BORGMACHINE_SCRIPT_PRE_HOOK="/usr/local/bin/check-mount"
```

Run a backup using the rules defined in the workstation profile:

```bash
borgmachine workstation backup
```

Restores an exact file or directory target from the workstation profile:

```bash
borgmachine workstation restore /home/user/projects/my-app
```

Note: The target path must not exist at the destination prior to restoration to avoid accidental overwrites.

List files in an archive:

```bash
cd ~/projects
borgmachine workstation ls
```

Display deduplicated storage consumption for all archives in the repository:

```bash
borgmachine workstation size
```

Run arbitrary Borg subcommands directly against the profile repository without setting environment variables manually:

```bash
borgmachine workstation borg info
```

#### Script: findup

Search upward through the directory hierarchy starting from the current physical directory until a matching entry is found or root (`/`) is reached. Prints the absolute path of the first match found.

Usage:

```bash
findup [OPTION] [--] RELATIVE_PATH
```

Options:

- `-a, --any`: Match any entry (default).
- `-f, --file`: Match regular files.
- `-d, --directory`: Match directories.
- `-h, --help`: Display help and exit.

Example 1: Find the root of a Git repository from a deep subdirectory:

```bash
git_dir="$(findup -d .git)"
project_root="${git_dir%/*}"
```

Example 2: Locate the nearest project configuration file (such as `pyproject.toml`):

```bash
if config_file="$(findup pyproject.toml)"; then
  printf 'Using config: %s\n' "$config_file"
fi
```

#### Script: over

This program simply displays a notification. It can be used in the terminal while another command is running. Once the command finishes executing, a notification is displayed, informing the user that the process has completed.

#### Script: chroot-shell

Initialize and enter a chroot environment safely.

This script validates the target directory, verifies root privileges, and binds essential system directories (dev, proc, sys, run) before dropping into an interactive shell. It implements an EXIT trap to ensures that all bind mounts are cleanly unmounted when the user exits the chroot session.

Usage:

```
chroot-enter <chroot_directory>
```

#### Script: osid

Detects the current operating system and prints a short identifier.

- On macOS, it prints "darwin".
- On Linux, it prints the value of $ID from /etc/os-release.
- If the OS cannot be determined, it prints "unknown".

Usage:
```
osid
```

#### Script: largs

This script reads from standard input and executes a command for each line, replacing `{}` with the content read from stdin. It expects `{}` to be passed as one of the arguments and will fail if `{}` is not provided.

This script is an alternative to xargs.
``` bash
{ echo "file1"; echo "file2"; } | largs ls {}
```

#### Script: is-battery-discharging

Returns an exit code of 0 when the system is discharging (running on battery power) and 1 when charging or if no battery is detected.

Note: This script is specific to Linux operating systems. The state is determined by reading directly from the sysfs pseudo-file system (/sys/class/power_supply).

Because the script communicates via standard exit codes, it is designed to be used directly in conditional statements. Example using an if statement to trigger power-saving commands:
```sh
if is-battery-discharging; then
  echo "System is on battery power. Dimming screen..."
  # Insert commands to reduce power consumption here
else
  echo "System is connected to AC power."
fi
```

#### Script: ncpu

The `ncpu` script prints the number of CPU cores. It provides a portable, POSIX-compliant method to dynamically determine this count across different UNIX-like operating systems.

Key features of this implementation:

- Support Linux, macOS, BSD, and Solaris environments (`getconf`, `nproc`, and `sysctl`).
- If all hardware checks fail or are missing, it safely falls back to `1` to prevent syntax errors in downstream commands.
- It avoids Bash-specific syntax, ensuring it runs reliably in minimal shell environments like `dash` or standard `/bin/sh`.
- It redirects standard error to `/dev/null` to prevent terminal pollution if a specific tool is not installed on the host system.

Usage:

```
./ncpu [--ignore <number>]

Options:
  -h, --help       : Show the help message and exit.
  --ignore <number>: Subtracts the specified number of cores from the total.
  If the resulting calculation is less than 1, it defaults to 1.
```

## License

Copyright (C) 2012-2026 [James Cherti](https://www.jamescherti.com)

This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.

You should have received a copy of the GNU General Public License along with this program.

## Links

- [bash-stdops @GitHub](https://github.com/jamescherti/bash-stdops)
- [Article: bash-stdops - A collection of Bash helper scripts that facilitate operations](https://www.jamescherti.com/bash-stdops-collection-of-bash-scripts/)
