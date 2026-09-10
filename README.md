# System Commands

Study notes for the **System Commands (SC)** course — a set of Jupyter
notebooks and companion markdown files covering the Linux command line,
shell, scripting, networking, editors, virtualisation, and WSL.

Each topic folder holds:

- Notebooks (`.ipynb`) styled with a consistent visual system (thick
  dividers around section headers, emoji topic markers, a contents table
  at the top, alt-text + italic captions on every slide image).
- A per-folder `image/` subfolder with one folder per notebook.
- Companion `.md` files where useful (placeholders for now in most
  folders).

---

## Contents at a glance

| Folder | Topic |
| :---- | :---- |
| [`linux/`](linux/) | 🐧 Linux command line — filesystem, permissions, processes, package managers, plus deep-dives on `grep`, hardware inspection, storage, and shell internals |
| [`scripting/`](scripting/) | 📜 Automating with shell scripts, `sed`, `awk`, and cron |
| [`network/`](network/) | 🌐 Computer networking — OSI/TCP-IP, IP addresses, ports, SSH, network tools |
| [`vm/`](vm/) | 💻 Operating systems, virtual machines, hypervisors, and WSL |
| [`editor/`](editor/) | 📝 Command-line editors — `ed`, `nano`, `vi`, `emacs` |

---

## Layout — every notebook, one click away

### 🐧 [`linux/`](linux/)

The core of the course. Read `linux.ipynb` first — it's the top-level
reference and links out to the deep-dives.

| Notebook | Topic |
| :---- | :---- |
| [`linux.ipynb`](linux/linux.ipynb) | 🐧 Linux — top-level System Commands reference (25 sections, whole-tree table of contents) |
| [`the-filesystem.ipynb`](linux/the-filesystem.ipynb) | 📁 The unified hierarchy, FHS, paths, file types, inodes, links |
| [`grep-and-regex.ipynb`](linux/grep-and-regex.ipynb) | 🔎 `grep` + BRE / ERE / PCRE regex — the complete reference |
| [`combining-redirection-and-pipes.ipynb`](linux/combining-redirection-and-pipes.ipynb) | 🔀 Command separators, redirection operators, and pipes |
| [`know_your_hardware.ipynb`](linux/know_your_hardware.ipynb) | 🔍 CPU, storage, GPU, memory, battery, network, and thermal inspection commands |
| [`managing_storage.ipynb`](linux/managing_storage.ipynb) | 💾 LVM and RAID — pooling disks, resizing, redundancy |

Sub-folders:

- [`linux/shell/`](linux/shell/) — the shell you land in when you open a terminal
- [`linux/question-practice/`](linux/question-practice/) — 10 practice questions

### 🐚 [`linux/shell/`](linux/shell/)

| Notebook | Topic |
| :---- | :---- |
| [`shell_intro.ipynb`](linux/shell/shell_intro.ipynb) | 🐚 What a shell is, the login sequence, common shells compared |
| [`shell_variables.ipynb`](linux/shell/shell_variables.ipynb) | 📦 Shell variables — declaration, scope, environment, quoting |
| [`prompt_strings.ipynb`](linux/shell/prompt_strings.ipynb) | 💬 `PS1` and friends — how to customise the shell prompt |
| [`tmux.ipynb`](linux/shell/tmux.ipynb) | 🖥️ `tmux` — the terminal multiplexer |

### 📜 [`scripting/`](scripting/)

| Notebook | Topic |
| :---- | :---- |
| [`scripting_intro.ipynb`](scripting/scripting_intro.ipynb) | 📜 What a script is, shebangs, execution, and the shell-script mindset |
| [`shell_scripting.ipynb`](scripting/shell_scripting.ipynb) | 🐚 Shell scripting — variables, conditionals, loops, functions |
| [`shell_programming.ipynb`](scripting/shell_programming.ipynb) | 🧠 Shell programming — advanced features, arrays, arithmetic, parameter expansion |
| [`sed_scripting.ipynb`](scripting/sed_scripting.ipynb) | ✏️ `sed` — the stream editor |
| [`awk_scripting.ipynb`](scripting/awk_scripting.ipynb) | 📊 `awk` — a language for processing fields and records |
| [`scheduling.ipynb`](scripting/scheduling.ipynb) | ⏰ `cron`, `at`, and the systemd timers — scheduling scripts |

### 🌐 [`network/`](network/)

| Notebook | Topic |
| :---- | :---- |
| [`network.ipynb`](network/network.ipynb) | 🌐 Computer networking — devices, OSI vs TCP/IP, IPs, ports, protocols, firewalls, SSH, `curl`/`wget`, `nc` |

### 💻 [`vm/`](vm/)

| Notebook | Topic |
| :---- | :---- |
| [`vm.ipynb`](vm/vm.ipynb) | 💻 Operating systems, kernel & shell, CLI vs CLE, VMs, hypervisors (type 1 vs type 2) |
| [`wsl/wsl.ipynb`](vm/wsl/wsl.ipynb) | 🐧 Windows Subsystem for Linux — WSL 1 vs WSL 2, installation, interop, networking, `.wslconfig` |

### 📝 [`editor/`](editor/)

| Notebook | Topic |
| :---- | :---- |
| [`command-line-editor.ipynb`](editor/command-line-editor.ipynb) | 📝 `ed`, `nano`, `vi`/`vim`, `emacs` — four editors compared |

---

## Style conventions

Every reference notebook in this tree follows the same visual system:

- **Thick divider (six `---` lines)** around each section header, so
  sections are visually unmistakable on scroll.
- **Emoji topic marker** in the title and every section header
  (`## N · 🎯 Section title`).
- **`🗂️ Contents` table** near the top listing every section.
- **Alt-text and italic caption** under each slide image, so images
  are searchable + readable alongside the picture.
- **Cross-refs to sibling notebooks** at the top and bottom of each
  file, using relative paths.

The reference file is
[`linux/know_your_hardware.ipynb`](linux/know_your_hardware.ipynb) —
copy its shape when adding new notes.

---

## Companion `.md` files

Most folders have a `topic.md` next to the `topic.ipynb`. Right now
most of these are empty placeholders — they exist to be filled with
short cheat-sheet-style notes that don't warrant a full notebook.
`awk.md`, `sed.md`, `vm.md`, `wsl.md`, `linux.md`, `network.md`,
`shell.md`, `scripting.md`, `editor.md`, and
`pattern_matching.md` / `software_management.md` are all placeholders.

The one exception is [`sc.md`](sc.md) — a single-file, flat-text
version of the whole reference, useful when you want to `grep` across
everything at once from the command line.
