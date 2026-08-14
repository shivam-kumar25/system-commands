# Linux

Linux is a **kernel** (the core component of an operating system) that acts as a bridge between hardware and software. It is **open-source** and **free to use**.

---

## Popular Linux Distributions

| Distribution | Description |
| ------- | --------- |
| `Debian` | Purpose: Primarily used on servers due to its stability and reliability. Known for its stability and minimal bugs. Ubuntu (Based on Debian): Ubuntu is a popular Linux distribution based on Debian, developed by Canonical Ltd. It is designed with user-friendliness in mind, making it an excellent choice for beginners and professionals alike. Linux Mint (Based on Ubuntu): Known for its ease of use. Ideal for beginners transitioning from Windows.  Pop OS (Based on Ubuntu): Tailored for developers, creators, and gamers. |
| `Red Hat Enterprise Linux (RHEL)` | A commercial distribution for enterprises. Requires a subscription for support services. Fedora (Sponsored by Red Hat): Focuses on cutting-edge features and innovation. Serves as the upstream for RHEL. CentOS (Discontinued): Previously based on RHEL. Known for its stability in server environments. CentOS Stream: Acts as a midstream between Fedora (upstream) and RHEL (downstream). Rocky Linux: Created after the discontinuation of CentOS. Provide feature parity and binary compatibility with RHEL. |
| Alma Linux: | |
| `Arch Linux` | Known for its customizability and being a rolling-release distribution. Provides a bare-bones setup where users choose their packages. Manjaro (Based on Arch Linux): Simplifies installation and is user-friendly. Still follows the rolling-release model. EndeavourOS: Artix Linux: |
| `openSUSE` | Available in two versions: Tumbleweed (Rolling release). Leap (Stable release). |
| `Gentoo` | A source-based distribution. Users compile software, allowing for performance optimization. |
| `Void` | Independent rolling release using the X Binary Package System. Avoids systemd by using alternative init systems like runit. |

---

## Desktop Environments

A desktop environment is a collection of software components that provide functionality, aesthetics, and usability to a desktop operating system. It is designed to offer a graphical user interface (GUI) and various utilities to facilitate interaction with the system.

A desktop environment is a collection of software designed to give functionality and a certain look and feel to a desktop operating system. It is a combination of a window manager, a file manager, a panel, and other software that provides a graphical user interface and utilities to a regular desktop user, such as volume and brightness control, multimedia applications, settings panels, etc.

A desktop environment (DE) is a collection of software providing a graphical user interface (GUI) and utilities for a desktop OS.

Popular Desktop Environments:

| GNOME: Simplistic, default for Ubuntu, Fedora, etc.             |
| :-------------------------------------------------------------- |
| KDE Plasma: Highly customizable, default for Kubuntu, OpenSUSE. |
| Xfce: Lightweight, known for speed and simplicity.              |
| LXQt: Lightweight, based on Qt.                                 |
| Cinnamon: Beginner-friendly DEs.                                |
| MATE:                                                           |

---

## Window Managers

A window manager is system software that controls the placement and appearance of windows within a windowing system in a graphical user interface. It is a part of the desktop environment, but can also be used standalone.

System software that controls the placement and appearance of windows in a GUI.

Popular Window Managers:

| Openbox: Lightweight and fast.                         |
| :----------------------------------------------------- |
| i3: A beginner-friendly tiling window manager.         |
| awesome: Configurable and written in Lua.              |
| bspwm: Tiling manager using binary space partitioning. |
| dwm: Minimalistic and written in C.                    |

---


---

## GUI || CLI

Both the command line interface (CLI) and the graphical user interface (GUI) are simply shells over the operating system’s kernel. They let you interact with the kernel, perform actions and run applications.

| GUI: The GUI requires a mouse and a keyboard, and is more intuitive and easier to use for beginners. But it is also slower and less efficient than the CLI. The GUI severely limits the user’s ability to automate tasks and perform complex operations. The user can only perform those operations that the developers of the GUI have thought of and implemented. |
| :--------------------------------------------- |
| CLI: The CLI is faster and more efficient than the GUI as it lets the user use the keyboard to perform actions. Instead of clicking on predefined buttons, the CLI lets you construct your instruction to the computer using syntax and semantics. The CLI lets you combine simple commands that do one thing well to perform complex operations. The biggest advantage of the CLI is that it lets you automate tasks. It might be faster for some users to rename a file from file1 to file01 using the GUI, but it will always be faster to automate this using the CLI if you want to do this for thousands of files in the folder. |

---


## Linux File System,

In Linux, the file system follows a unified hierarchical structure, unlike Windows, which uses drive letters (e.g., C:, D:) for different partitions. All directories and files are organized as a single tree structure with the root directory (/) as its base.

All linux distributions adhere to the **Filesystem Hierarchy Standard (FHS)**, which defines the directory structure and its contents in Unix-like operating systems. This standard ensures consistency across different Linux distributions, making it easier for users and developers to navigate and manage files.

Available at : https://refspecs.linuxfoundation.org/fhs.shtml 

![1783080795448](image/linux/1783080795448.png)

