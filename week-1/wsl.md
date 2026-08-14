
# Windows Subsystem for Linux (WSL)

WSL, or **Windows Subsystem for Linux**, is a compatibility layer developed by [Microsoft](https://www.microsoft.com?utm_source=chatgpt.com) that allows Linux environments to run directly inside Windows without requiring a traditional virtual machine or dual boot setup.

It enables users to run Linux distributions such as Ubuntu, Debian, Kali Linux, and openSUSE directly on a Windows system.

This means a Windows machine can run Linux command-line tools, shells, package managers, scripting environments, development tools, and even graphical Linux applications in many cases.

> WSL is especially useful for developers, DevOps engineers, cybersecurity learners, backend engineers, and students who need Linux tools while still working in a Windows environment.

## Why Developers Use WSL

WSL became extremely popular because modern software development is heavily centered around Linux tools and Linux server environments. Most backend systems, cloud infrastructure, container platforms, DevOps pipelines, and AI workflows are designed with Linux as the primary target environment.

A Windows user working in backend development often needs tools such as Bash, SSH, Python environments, Docker containers, package managers, or Linux-specific build systems. Running these tools directly on Windows has historically been inconvenient because many were designed for Unix-like systems.

WSL solves this by giving Windows users direct access to Linux tooling.

This means a developer can write code in Windows using tools like [VS Code](https://code.visualstudio.com?utm_source=chatgpt.com), store project files on their machine, and still run Linux commands in the same workflow. This combination gives users the convenience of Windows applications together with the power of Linux development tools.

---

## WSL Commands

The `wsl` command is used to interact with the WSL subsystem. It is available in PowerShell and Command Prompt. The command provides options to manage installed Linux distributions, launch shells, and configure WSL settings.

The general syntax is:

```PowerShell
wsl [option]
```

> This command acts as the main interface between Windows and installed Linux distributions.

---

## WSL Installation

Installing WSL means configuring Windows so it can host and run Linux distributions such as Ubuntu, Debian, or Kali Linux directly inside the Windows environment.

Unlike dual boot, WSL installation does not replace Windows with Linux. Unlike a traditional virtual machine, it does not require the user to manually create and manage a separate guest OS. Instead, Windows is extended with the components required to support Linux execution natively.

After installation, Windows remains the primary operating system, but it gains the ability to launch Linux shells, run Linux binaries, manage Linux filesystems, and support Linux-based development workflows.

The simplest installation command is:

```PowerShell
wsl --install
```

This performs the full default installation. It:

- Enables WSL
- Enables Virtual Machine Platform
- Installs WSL 2
- Downloads Linux kernel
- Installs default distro (usually Ubuntu)

---

### Installing a Specific Linux Distribution

WSL does not restrict users to Ubuntu. Multiple Linux distributions are available.

To see available distributions:

```PowerShell
wsl --list --online

or

wsl -l -o
```

To install a specific distro:

```PowerShell
wsl --install -d Ubuntu
```

Example:

```PowerShell
wsl --install -d Debian

or

wsl --install -d kali-linux
```

This is useful because different users prefer different Linux ecosystems.

Example:

- Ubuntu → general development
- Debian → stability
- Kali → cybersecurity
- openSUSE → enterprise/dev workflows

---

### Checking Installed Distributions

To see installed distributions:

```PowerShell
wsl --list --verbose

or shorthand

wsl -l -v
```

This shows:

- distro name
- current state
- WSL version

This command is used frequently for system management.

---

## Launching WSL

To start default distro:

```PowerShell
wsl
```

This opens the default Linux distribution.

To open a specific distro:

```PowerShell
wsl -d Ubuntu

or

wsl -d Debian
```

This is useful when multiple distros are installed.

---

### Changing Default Distribution

If multiple Linux distributions are installed, one can be set as default.

```PowerShell
wsl --set-default Ubuntu
```

After this, running:

```PowerShell
wsl
```

opens Ubuntu automatically.

---

### Shutdown and Restart

To stop all running WSL instances:

```PowerShell
wsl --shutdown
```

This fully shuts down all distributions.

To terminate a specific distro:

```PowerShell
wsl --terminate Ubuntu
```

This stops only Ubuntu.

---

### Uninstalling a Distribution

To remove a specific distro:

```PowerShell
wsl --unregister Ubuntu
```

This completely removes:

- distro
- files
- settings
- installed packages

> Important: This operation is destructive and deletes all data inside that distro.

---

## Uninstalling WSL Completely

To fully remove WSL:

1. Uninstall all distributions
2. Disable WSL feature
3. Disable Virtual Machine Platform

```PowerShell
dism.exe /online /disable-feature /featurename:Microsoft-Windows-Subsystem-Linux
```

and:

```PowerShell
dism.exe /online /disable-feature /featurename:VirtualMachinePlatform
```

After reboot, WSL is removed.






