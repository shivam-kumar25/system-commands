# System Commands

---

## Command Line Environment (CLI Environment)

A **Command Line Environment (CLE)**, also called a **Command Line Interface (CLI) environment**, is a text-based environment in which users interact with a computer system by typing commands instead of using graphical elements such as buttons, icons, or menus.

In a command line environment, communication between the user and the operating system happens entirely through textual commands and textual output. Instead of clicking actions visually, the user explicitly tells the system what to do by writing commands using specific syntax.

For example, instead of opening a file manager and navigating through folders visually, a user in a command line environment may type:

```Bash
cd Documents/projects
ls
```

The system reads the command, interprets its meaning, executes the requested operation, and returns output back to the user in textual form.

This creates a direct interaction model between user and operating system.

---

### Main Components of a Command Line Environment

A command line environment is not a single component. It consists of multiple layers working together. The main components of a command line environment are:

- **Terminal**
- **Shell**
- **Operating System**
- **Command Utilities**

Each plays a different role.

---

#### Terminal

**The terminal provides the interface through which users interact with the command line environment.**

A terminal is a program that provides a way to interact with the shell. It is a program that provides a text-based interface to the shell. It is also known as a _terminal emulator_.

A **terminal emulator** is software that provides a command-line interface within a graphical desktop environment. It mimics the functions of traditional hardware terminals, enabling users to access the shell (e.g., Bash, Zsh).

| Some popular terminal emulators are:                                                 |
| :----------------------------------------------------------------------------------- |
| ▶ Windows-Terminal\- The default terminal emulator for Windows.                     |
| ▶ gnome-terminal\- The default terminal emulator for the GNOME desktop environment. |
| ▶ konsole\- The default terminal emulator for the KDE desktop environment.          |
| ▶ xfce4-terminal\- The default terminal emulator for the Xfce desktop environment.  |
| ▶ alacritty\- A terminal emulator known for its speed and simplicity.               |

##### Shortcuts in the Terminal

Ctrl \+ C Terminate the current process
Ctrl \+ D Exit the shell
Ctrl \+ L Clear the terminal screen
Ctrl \+ A Move the cursor to the beginning of the line
Ctrl \+ E Move the cursor to the end of the line
Ctrl \+ U Delete from the cursor to the beginning of the line
Ctrl \+ K Delete from the cursor to the end of the line
Ctrl \+ W Delete the word before the cursor
Ctrl \+ Y Paste the last deleted text
Ctrl \+ R Search the command history
Ctrl \+ Z Suspend the current process
Ctrl \+ \\\\ Terminate the current process
Ctrl \+ S Pause the terminal output
Ctrl \+ Q Resume the terminal output

---

#### Shell

**The shell is the command interpreter. It reads commands entered by the user, parses them, and decides how they should be executed.**

The shell is a program that interprets and executes commands entered by the user. It is also known as a command-line interpreter. The shell is the interface between the user and the operating system.

Examples:

- Bash
- Zsh
- PowerShell
- Fish

---

##### Shell Variables

**Accessing Variables**:
To access the value of a shell variable, prefix the variable name with `$` or use `${}`.

```bash


```

---

**Printing All Shell Variables**:

```bash

```

---

**Listing Shell Variables Starting with a Specific Letter**:

---

To check if a variable exists:

---

---

#### Operating System

**The operating system performs the actual execution.**

The shell passes commands to the operating system, and the operating system uses system resources such as CPU, memory, storage, and processes to carry out the requested task.

```text

Example flow:

User → Terminal → Shell → Operating System → Output
```

---

#### Command Utilities

**Command utilities are low-level commands that perform actual tasks.**

The command utilities are the basic file, shell, and text manipulation utilities of the operating system.

Examples:

- `ls`
- `cp`
- `mv`
- `cat`
- `less`
- `grep` ...

Each utility is designed to perform specific operations.

---

## Command Prompt

**Command Prompt**, commonly called **CMD**, is the default command-line interpreter in Windows that allows users to interact with the operating system using text-based commands. It provides a command line environment where users can execute system commands, manage files and directories, run scripts, automate tasks, and control various system-level operations.

It serves as one of the oldest and most fundamental command-line tools in the Windows ecosystem.

Instead of interacting with the system through graphical interfaces such as File Explorer, settings menus, or desktop icons, Command Prompt allows users to communicate directly with Windows by typing commands.

---

GNU Core Utils,
The GNU Core Utilities are the basic file, shell, and text manipulation utilities of the GNU operating system. These are the utilities that are used to interact with the operating system and perform basic operations.

**`cd`**: Change the current working directory.
**`mkdir`**: Create a new directory.
**`rm`**: Remove a file.
**`cp`**: Copy a file.
**`mv`**: Move or rename a file.
**`chmod`**: Change the permissions of a file.
**`ps`**: Display information about running processes.
**`uname`**: Print system information (e.g., kernel, OS, architecture).
**`man`**: View the manual pages for a command.
**`help`**: Display information about shell syntax or built-in commands.

ls      List the contents of a directory
cd     Change the current working directory
pwd      Print the current working directory
mkdir     Create a new directory
rmdir     Remove a directory
touch      Create a new file
rm     Remove a file
cp     Copy a file
mv    Move a file
echo    Print a message
cat    Concatenate and display the contents of a file
less   Display the contents of a file one page at a time
head    Display the first few lines of a file
tail    Display the last few lines of a file
find    Find files and directories
locate    Find files and directories
which     Find the location of a command
uname     Print system information
ps     Display information about running processes
kill    Terminate a process
chmod     Change the permissions of a file
chown     Change the owner of a file
chgrp     Change the group of a file
date     Print the current date and time
cal, ncal      Print a calendar
df     Display disk space usage
du     Display disk usage
free     Display memory usage
top     Display system information
history     Display the command history
sleep    Pause the shell for a specified time
true    Do nothing, successfully
false    Do nothing, unsuccessfully
tee       Read from stdin and write to stdout and files
whoami   Print the current user
groups      Print the groups the user belongs to
**`clear        Clear the terminal screen  // ctrl + L`**
**`exit     Exit the shell   // ctrl + D`**

---

#### Running Multiple Commands at Once

#### Conditional Command Execution

#### Chaining Commands with Pipe ( | )

---

### `>>> Manuals`

Manuals are system-provided documentation resources that help users understand commands, utilities, programs, functions, configuration files, and system behavior. In Unix and Linux environments, manuals are an essential part of learning because almost every tool comes with built-in documentation.

Instead of searching externally on the internet for syntax or usage, users can often access official documentation directly from the terminal. Manual systems in Unix-like environments mainly include:

- `man`
- `info`
- `help`

Although all three provide documentation, they differ in structure, detail, and use cases.

---

#### `man` Command

Manual pages are a type of software documentation that provides details about a command, utility, function, or file format. They are usually written in a simple and concise manner and provide information about the command’s syntax, options, and usage.

The basic syntax of the "man" command is as follows:

```bash
man [option] [command_name]

or

man [command_name]
```

Here,
"****option****" refers to additional flags that modify the behavior of the "man" command,
"****command_name****" is the Linux command or utility for which you want to access the manual.

![1783075481498](image/sc/1783075481498.png)

---

#### `info` Command

The **`info`** command is used in Unix-like operating systems to display **info pages**, which provide detailed documentation about commands and utilities. These pages are often more comprehensive than man pages and are organized like hypertext documents, allowing for easy navigation through sections.

`h`: Display the help page with navigation instructions.
`q`: Exit the info page.
`n`: Move to the next node (chapter/section).
`p`: Move to the previous node.
`u`: Move up one level (to the parent node).
`d`: Move down one level (to a sub-node).
`l`: Move to the last node.
`t`: Move to the top node.
`g`: Go to a specific node by name.
`<enter>`: Follow a link to the referenced node.
`m`: Display the menu (list of available nodes).
`s`: Search for a string (case-insensitive).
`S`: Search for a string (case-sensitive). |

---

#### `help` Command

---

### `>>> System Information`

System information commands are commands used to retrieve details about the operating system, hardware, memory, storage, CPU, processes, users, and overall system state. These commands help users inspect how the system is configured and understand what resources are available or currently in use.

They are especially important in Linux because most system administration, monitoring, debugging, and troubleshooting tasks begin with gathering system information.

---

#### `uname` Command

The uname command prints system information. It can take flags to print specific information about the system. By default, it prints only the kernel name.

The **`uname`** command is used to print system information in Unix-like operating systems. It provides details about the kernel, operating system, hardware, and other system-related information.

**`s`**: Print the kernel name (default behavior). Example: `Linux`
**`-n`**: Print the network node hostname. Example: `hostname`
**`-r`**: Print the kernel release. Example: `5.15.0-78-generic`
**`-v`**: Print the kernel version. Example: `#79~20.04.1-Ubuntu SMP`
**`-m`**: Print the machine hardware name (architecture). Example: `x86_64`
**`-p`**: Print the processor type (may return unknown on some systems). Example: `x86_64`
**`-i`**: Print the hardware platform. Example: `x86_64`
**`-o`**: Print the operating system. Example: `GNU/Linux`
**`-a`**: Print all available system information. Combines all the above information.

---

#### `ps` Command

The **`ps`** command in Linux is used to display information about **running processes**. It provides details such as process IDs (PIDs), terminal associations, execution times, and the commands being executed.

| Options for`ps`
**`-e`**: Displays information about all processes running on the system. **`-f`**: Shows a full-format listing with detailed information about processes. **`-u`**: Filters and displays processes owned by a specific user. **`-x`**: Includes processes that are not attached to a terminal. **`-aux`**: Lists all running processes in a detailed format, including those belonging to other users. **`-o`**: Customizes the output format to display specific columns of information (e.g., PID, CMD, %CPU). **`--forest`**: Displays processes in a hierarchical tree-like format to show relationships between parent and child processes.                                                                |

---

##### kill Command

The kill command is used to terminate a process. It takes the process ID as an argument.

The **`kill`** command is used to terminate a process by sending a signal to it. By default, it sends the **SIGTERM** signal to gracefully terminate a process. However, you can specify other signals to forcefully stop or manage processes.

![][image7]
**`[SIGNAL]`**: Specifies the signal to send. It can be a number or name (e.g., `-9` or `-KILL`).
**`PID`**: The Process ID of the process to terminate.

---

#### `free` Command

The free command displays information about the system's memory usage, including free, used, and available memory, as well as swap memory statistics. This command is helpful for monitoring system performance and diagnosing memory-related issues.

**b**: Show memory in bytes.
**k**: Show memory in kilobytes (default).
**m**: Show memory in megabytes.
g: Show memory in gigabytes.
h: Display memory in a human-readable format (e.g., MiB, GiB).
s: Continuously display memory usage at intervals (e.g., _s_ 5 shows every 5 seconds).
t: Show total memory (RAM \+ swap).
--help: Display help information about the command.

Display Memory Usage in Human-Readable Format

---

#### `df` Command

The **`df`** command provides information about the disk space usage of file systems, including the total, used, and available space. It is a useful tool for monitoring and managing storage.

![][image10]
**`[OPTIONS]`**: Modify the output or behavior of the command.
**`[FILE]`**: Specify a file or directory to show the disk space usage for the filesystem it resides on.

---

#### `du` Command

The **`du`** command displays the disk usage of directories and files. It provides details about the space consumed by each directory and subdirectory. This command is often used to analyze storage usage and identify large files or directories.


---

#### `top` Command

The `top` command provides real-time system monitoring.

```bash
top
```

It continuously updates system information such as:

- CPU usage
- memory usage
- running processes
- load average

This is one of the most important monitoring tools in Linux.

Press _q_ in keyboard to exit.

---

#### `lscpu` Command

The **lscpu** command displays CPU architecture information.

```bash
lscpu
```

It provides details such as:

- CPU architecture
- number of cores
- threads
- model name
- cache size

Useful for hardware inspection.

---

#### `lsblk` Command

The **lsblk** command lists block devices.

```bash
lsblk
```

It displays storage devices such as:

- HDD
- SSD
- partitions
- mounted devices

This helps visualize disk partitions.

---

#### `uptime` Command

The **uptime** command shows how long the system has been running.

```bash
uptime
```

This includes:

- current time
- system uptime
- active users
- load averages

Useful for server monitoring.

---

### `>>> File-System Navigation`

File system navigation commands are commands used to move through the directory structure of an operating system and inspect files or folders.

---

#### `pwd` Command

The pwd command prints the current working directory. The current working directory is the directory that the shell is currently in. The shell starts in the user’s home directory when it is opened. The pwd command prints the full path of the current working directory.

```bash
pwd
```

---

#### `ls` Command

Option,

`-a`: Show all files, including hidden ones.
`-l`: Long listing format with detailed information.
`-h`: Human-readable file sizes (when used with `-l`).
`-R`: Recursive listing of directories.
`-t`: Sort by modification time.
`-S`: Sort by file size.
`-F`: Append file type indicators (e.g., `/`, `*`).
`-d`: List directories only. `--color`: Enable color-coded output. `--tree`: Display files in a tree-like structure (if supported).

##### Important Options in `ls`

```bash
ls -l
```

The **`ls -l`** command provides a **detailed (long) listing** of files and directories, including permissions, ownership, size, and timestamps.

![1783074746609](image/sc/1783074746609.png)

**File Type**: Identifies if it's a directory (`d`), file (`-`), or other types like symbolic link (`l`).
**Number of Hard Links**: Indicates the count of hard links to the file/directory.
**Size**: File size in bytes.
**Last Modified Timestamp**: The date and time the file was last modified.

---

#### `cd` Command

The **cd** command changes the current working directory. It takes the path to the directory as an argument.

| Navigate to the home directory: ![][image18] or ![][image19] Moving to the Root Directory (/) ![][image20] Go up one directory level: To move to the parent directory of the current directory, ![][image21]![][image22] ![][image23]`.` (dot) represents the current directory. Running `cd .` does nothing because it tells the system to stay in the same directory. ![][image24]![][image25] Go to the previous directory: To switch back to the last directory you were in, ![][image26] Absolute path navigation: Relative path navigation:

##### Special Navigation Symbols

When using the `cd` command, you can use the following special symbols to navigate to specific directories:

###### . (Current Directory)

```bash
cd .
```

---

###### .. (Parent Directory)

Represents the parent directory. Moves one level up.

```bash
cd ..
```

---

###### ~ (Home Directory)

Represents the current user’s home directory. Moves to home directory.

```bash
cd ~

or 

cd
```

---

###### / (Root Directory)

Represents the root of the filesystem.

```bash
cd /
```

Moves to root directory.

---

###### - (Previous Directory)

Moves back to previous directory.

```bash
cd -
```

---

### `>>> File Management Commands,`

File management commands are commands used to create, copy, move, rename, and delete files or directories in the Linux filesystem. These commands form the core of day-to-day filesystem operations because almost every workflow in Linux involves handling files and directories.

**`cp`**: Copy files and directories.
**`mv`**: Move or rename files or directories.
**`rm`**: Remove files or directories.
**`touch`**: Change file timestamps or create empty files.
**`mkdir`**: Create directories.
**`rmdir`**: Remove empty directories.

---

#### `touch` Command

The **touch** command is used to create new empty files or update timestamps of existing files.

```bash
touch file_name.file_type

example:

touch text.txt  # This creates an empty file named `text.txt` in the current directory.
touch app.py
```

It can take multiple file names as arguments.

```bash
touch file1.txt file2.txt file3.txt
```

If a file is already present, the touch command updates the last modified date and time of the file, but does not modify the contents of the file.

> Key Differences Between mkdir and touch
> **mkdir** creates directories, while **touch** creates files.

---

#### `mkdir` Command

The **mkdir** command is used to create new directories. It allows users to create single or multiple directories in one command and offers additional options for customization.

```bash
mkdir directory_name
```

You can create multiple directories in one command.

```bash
mkdir docs images scripts

# This creates three directories: docs, images, and scripts.

```

##### mkdir -p

The `-p` option allows creation of nested directories.

```bash
mkdir -p projects/python/basics
```

This creates:

```text
projects/
       └── python/  
              └── basics/
```

Without `-p`, this command would fail if parent directories do not already exist.

---

#### `rmdir` Command

The **rmdir** command is used to remove empty directories.

It is a safe way to delete directories because it ensures no files or subdirectories are accidentally removed. If a directory contains files, the **rmdir** command will fail, prompting users to use the **`rm`** command for more complex deletions.

```bash
rmdir directory_name
```

---

#### `rm` Command

The **rm** command is used to remove files and directories.

It is a powerful utility that can delete individual files, multiple files, empty directories, or entire directories with their contents.

```bash
rm [OPTIONS] [FILE/DIRECTORY_NAME(S)]
```

> **Important**: Unlike GUI environments, deleted files usually do not go to a recycle bin.

##### Force deletion without confirmation

`-f` (or `--force`): This option forces the deletion of files and directories without prompting for confirmation. It also ignores non-existent files, meaning it won't show any error if the file or directory does not exist.

```bash
rm -f file1.txt file2.txt

# This command will delete both `file1.txt` and `file2.txt` without prompting for confirmation.
```

##### Recursive deletion

`-r` (or `--recursive`): This option recursively deletes directories and their contents, including subdirectories and files.

```bash
rm -r directory_name

# This command will delete the `directory_name` directory and all its contents, including subdirectories and files.
```

##### Force recursive deletion

`-rf` (or `--force-recursive`): This option is a combination of `-r` and `-f`, which forces the deletion of directories and their contents without prompting for confirmation.

```bash
rm -rf directory_name

# This command will delete the `directory_name` directory and all its contents, including subdirectories and files, without prompting for confirmation.
```

##### Wildcard deletion

```bash
rm *.txt # This will delete all files with the .txt extension in the current directory.

```

---

#### `cp` Command

The **cp** command is used to copy files and directories from one location to another. It allows for various options to control how the copy operation is performed, such as whether to overwrite existing files, copy directories, or preserve file attributes.

```bash

```

`SOURCE`: The file or directory to be copied.
`DESTINATION`: The location where the source file or directory will be copied to

Copy a File

Copying Directories

Copy a File to Another Directory

Copy Multiple Files

Copy All Files to Another Directory

Copy Files Matching a Pattern

Copy Files Starting\Ending or Not Starting\Ending with a Specific Prefix

Copy Files Containing or Not Containing a Specific String

Copy Files with a Specific File Extension

---

#### `mv` Command

The **mv** command is used to move files or directories from one location to another, or to rename them. It works similarly to the **`cp`** (copy) command, but instead of creating a copy, it moves the file or directory to the specified destination.

```bash
mv [OPTIONS] SOURCE DESTINATION
```

**`SOURCE`**: The file or directory to be moved.
**`DESTINATION`**: The location where the source file or directory will be moved to.

##### Renaming Files

```bash
mv file1.txt new_name1.txt
```

This command will rename the file `file1.txt` to `new_name1.txt`.

##### Renaming Directories

```bash
mv directory1 new_name1
```

This command will rename the directory `directory1` to `new_name1`.

---

#### Wildcards in File Management Commands

`*` (Asterisk): Matches any number of characters.
`?` (Question Mark): Matches any single character.

---

### `>>> File Inspection Commands`

File inspection commands are commands used to examine the contents, properties, structure, and metadata of files without modifying them. While file management commands focus on creating, moving, copying, or deleting files, file inspection commands focus on understanding what a file contains and what information is associated with it.

The most important file inspection commands are:

- `file`
- `cat`
- `wc`
- `head`
- `tail`

---

#### `file` Command

The file command is used to determine the type of a file. It analyzes the contents of a file and identifies what kind of data it contains instead of relying only on the file extension.

```bash
file file_name

```

#### `cat` Command

The cat command is used to concatenate and display the contents of files.

The **cat** command is used to **concatenate** and **display** the contents of one or more files. It's commonly used to view files, combine multiple files, or create new files.

**`FILE`**: The file(s) whose contents are to be displayed or concatenated.
**`OPTIONS`**: Optional flags to modify the behavior of the command.

Common Options,
**`-n`**: Numbers all lines in the output.
**`-b`**: Numbers only non-blank lines in the output.
**`-s`**: Suppresses repeated blank lines (converts multiple consecutive blank lines into a single one).
**`-E`**: Adds a dollar sign (`$`) at the end of each line to indicate line endings.
**`-T`**: Shows tab characters as `^I`.
**`-v`**: Displays non-printing characters (except tabs and newlines) as `^` or `M-`.
**`--help`**: Displays help information about the command.

---

---

#### `head` Command

The **`head`** command is used to display the first few lines of a file. By default, it shows the first 10 lines, but this can be adjusted with options.

**`FILE`**: The file(s) whose contents you want to display.
**`OPTIONS`**: Optional flags to modify the command's behavior.

Common Options,
**`-n NUM`**: Display the first `NUM` lines of the file (where `NUM` is a number).
**`-c NUM`**: Display the first `NUM` bytes of the file.
**`--help`**: Display help information about the command.

---

#### `tail` Command

The **`tail`** command is used to display the last few lines of a file. By default, it shows the last 10 lines, but you can adjust this with options. It's commonly used to monitor logs or to view the end of large files.

![][image56]
**`FILE`**: The file(s) whose contents you want to view.
**`OPTIONS`**: Optional flags to modify the command's behavior.

Common Option,
**`-n NUM`**: Display the last `NUM` lines of the file (where `NUM` is a number).
**`-f`**: Follow the file as it grows. Useful for monitoring log files in real-time.
**`-c NUM`**: Display the last `NUM` bytes of the file.
**`--help`**: Display help information about the command.

---

#### `wc` Command

The **wc** (word count) command is used to count the number of lines, words, characters, and bytes in a file. By default, it displays the number of lines, words, and characters in the file. It's a simple and useful command for getting basic statistics about the contents of a file.

`FILE`: The file(s) to be analyzed.
`OPTIONS`: Optional flags to modify the behavior of the command.

| Common Options,**`-l`**: Display the number of lines in the file. **`-w`**: Display the number of words in the file. **`-c`**: Display the number of characters in the file. **`-m`**: Display the number of characters (useful for multibyte characters like UTF-8). **`-L`**: Display the length of the longest line. **`--help`**: Display help information about the command.

---

#### `>>> Pager Commands`

Pager commands are commands used to display file contents one screen (or one page) at a time, instead of printing the entire content at once. They are especially useful when working with large files such as log files, configuration files, documentation, or command outputs that do not fit on a single terminal screen.

Without pager commands, displaying a large file using commands like `cat` can flood the terminal with hundreds or thousands of lines, making the output difficult to read.

For example:

```bash
cat huge_log.txt
```

If `huge_log.txt` contains 5000 lines, the terminal will immediately print all lines. Most of the useful information may scroll out of view.

Pager commands solve this problem by controlling output display and allowing users to navigate through content interactively.

The most commonly used pager commands in Linux are:

- `more`
- `less`

These commands allow users to read large files comfortably from the command line.

---

##### `less` Command

The **`less`** command is used to view the contents of a file one screen at a time. It allows for easy navigation within large files, making it an essential tool for viewing long logs or large files without opening them entirely in the terminal.

`FILE`: The file(s) whose contents you want to view.
`OPTIONS`: Optional flags to modify the command's behavior.

| Common Option,**`-n`**: Disable line numbering (by default, line numbers are displayed). **`-N`**: Show line numbers at the beginning of each line. **`-S`**: Disable line wrapping; lines that are too long will be truncated. **`-X`**: Prevents clearing the screen after exiting. **`--help`**: Display help information about the command.                                                                                   |
| → Navigation Keys**Space**: Scroll down one page. **b**: Scroll up one page. **Enter**: Scroll down one line. **y**: Scroll up one line. **G**: Go to the end of the file. **g**: Go to the beginning of the file. **/search\_term**: Search for a string in the file (press `n` to go to the next match). **?search\_term**: Search backward for a string in the file. **q**: Quit and exit **`less`**. |

---

##### `more` Command

---

### `>>> Text Processing`

Text processing commands are commands used to read, search, filter, transform, analyze, and manipulate textual data in Linux. Since Linux treats configuration files, logs, scripts, source code, and command outputs primarily as text, text processing becomes one of the most important parts of command-line workflows.

In Linux, a huge amount of useful information exists in text form. System logs are text files, configuration files are text files, shell scripts are text files, and even command outputs are usually plain text. Because of this, efficient handling of text is a core skill in Linux.

The most commonly used text processing commands include:

- `echo`
- `grep`
- `sed`
- `sort`
- `uniq`
- `cut`
- `tr`
- `sed`
- `awk`

---

#### `echo` Command

The **`echo`** command is used to display a message or the value of a variable to the terminal. It is a fundamental command used for outputting text or variables, making it especially useful in scripts or for simple notifications.

`STRING`: The message or text to be printed to the terminal. It can also be a variable or special character.
`OPTIONS`: Optional flags to modify the behavior of the output.

`-n` (No Newline) Prevents `echo` from automatically adding a newline at the end of the output. Without `-n`, `echo` prints a new line by default.

`-e` (Enable Escape Sequences) Enables interpretation of special escape sequences like `\n` (newline), `\t` (tab), `\b` (backspace), and more.

`-E` (Disable Escape Sequences, Default Behavior) Ensures that special escape sequences are treated as plain text. This is the **default behavior** in most shells.

##### Printing Text

Everything inside**double quotes (`""`)** is displayed as output.

##### Printing Variables

Printing Variables To print the value stored inside a **variable**, ![][image51] `$VARIABLE_NAME` gets replaced by its actual value. **Double quotes (`""`)** allow variable expansion.

> Using Single Quotes (`''`) : The **variable name is printed as it is** (no expansion occurs). Single quotes (`''`) **prevent variable substitution**.

##### Printing Special Characters

**`\n`**: Newline (moves output to the next line).
**`\t`**: Horizontal tab (inserts a tab space).
**`\b`**: Backspace (moves cursor back by one space).
**`\r`**: Carriage return (moves the cursor to the beginning of the line).
**`\a`**: Alert (produces a beep sound).
**`\\`**: Backslash (prints a backslash).
**`\"`**: Double quote (prints a double quote).

---

#### `grep` Command

The **grep** command is one of the most important text processing tools in Linux. It searches for lines containing a specific pattern.

```bash
grep pattern filename
```

```bash
grep error logs.txt
```

This searches for all lines containing the word `error`. Suppose `logs.txt` contains:

```text
server started
database error
connection success
```

Than the output will be:

```text
database error
```

Only matching lines are displayed. This makes `grep` extremely powerful for searching logs, files, and command outputs.

##### Ignore case

```bash
grep -i error logs.txt
```

Matches:

- error
- ERROR
- Error

##### Show line numbers

```bash
grep -n error logs.txt
```

Example output:

```text
12: database error
```

##### Invert match

```bash
grep -v error logs.txt
```

Shows lines that do **not** contain `error`.

##### Recursive search

```bash
grep -r error .
```

Searches all files recursively in current directory.

---

##### `sort` Command

The **sort** command sorts lines in a file alphabetically or numerically.

```bash
sort filename
```

```bash
sort names.txt
```

Suppose file contains:

```text
Shivam
Ankit
Rahul
```

The output will be:

```text
Ankit
Rahul
Shivam
```

Lines are sorted alphabetically.

##### Numeric sorting

```bash
sort -n numbers.txt
```

This sorts numerically instead of alphabetically.

---

##### `uniq` Command

The **uniq** command removes consecutive duplicate lines.

```bash
uniq filename
```

Example:

```text
apple
apple
banana
banana
orange
```

After:

```bash
uniq fruits.txt
```

the output will be:

```text
apple
banana
orange
```

> Important: `uniq` removes only adjacent duplicates. This is why it is often used with `sort`.

---

##### `cut` Command

The **cut** command extracts specific columns or fields from text.

```bash
cut [option] filename
```

Suppose file contains:

```text
Shivam,21,Chennai
Ankit,20,Delhi
```

Extract first field:

```bash
cut -d "," -f 1 data.txt
```

Output:

```text
Shivam
Ankit
```

Explanation:

- `-d` specifies delimiter
- `-f` specifies field number
- `1` specifies first field

This is useful for CSV-style data.

---

##### `tr` Command

The **tr** command translates or replaces characters.

```bash
tr old new
```

```bash
echo hello | tr a-z A-Z

# Converts lowercase letters to uppercase.
# Output: HELLO
```

Another example:

```bash
echo "linux" | tr x z

# Replaces 'x' with 'z'.
# Output: linuz
```

---

#### `sed` Command

The **sed** command stands for **Stream Editor**.

It is used to search, replace, insert, or delete text automatically.

```bash
sed 'operation' filename
```

```bash
sed 's/error/warning/' logs.txt

# This replaces first occurrence of 'error' with 'warning'.
```

```text
Suppose input file contains:

database error 
connection success

After:

database warning
connection success
```

##### Replace all occurrences

```bash
sed 's/error/warning/g' logs.txt
```

Here:

- `s` → substitute
- `g` → global replacement

`sed` is extremely powerful for automated text editing.

---

#### `awk` Command

The `awk` command is a powerful text-processing language designed for pattern scanning and structured text analysis.

It works especially well with column-based data.

```bash
awk '{action}' filename
```

```bash
awk '{print $1}' data.txt
```

This prints the first column.

Suppose file contains:

```text
Shivam 21 Chennai
Ankit 20 Delhi
```

the output will be:

```text
Shivam
Ankit
```

Print first and third columns:

```bash
awk '{print $1, $3}' data.txt
```

the output will be:

```text
Shivam Chennai
Ankit Delhi
```

`awk` is extremely useful for:

- extracting columns
- generating reports
- structured text analysis

---

### `>>> Search Commands,`

Search commands are commands used to search for files, directories, or other resources within the Linux filesystem. These commands help users locate resources quickly without manually navigating through directories.

Search operations are extremely common in Linux because large systems may contain thousands or even millions of files. Manually locating specific files becomes inefficient, so search commands provide fast and powerful ways to find what is needed.

The most important search commands are:

- `find`
- `locate`

> **grep** command is used to search for patterns inside files or strings. So we keep it in text processing commands section.

#### `find` Command

The `find` command searches the filesystem in real time for files and directories based on specified conditions.

```bash
find path condition
```

```bash
find /home -name notes.txt

# This searches under `/home` for files named `notes.txt`.
```

Unlike `locate`, `find` searches the actual filesystem directly. This means results are always up-to-date.

Example usage:

- find files by name and type
- find files by size
- find files by type
- find files by modification time

##### Search directories only

```bash
find . -type d
```

Search files only:

```bash
find . -type f
```

Search Python files:

```bash
find . -name "*.py"
```

The `find` command is one of the most powerful Linux search tools.

---

#### ` locate Command

The `locate` command searches for files and directories using a prebuilt filesystem database.

```bash
locate filename
```

```bash
locate notes.txt

# Output: /home/shivam/Documents/notes.txt/home/shivam/Desktop/notes.txt

```

Unlike `find`, `locate` does not scan the live filesystem. Instead, it searches a database of indexed file paths.

Advantages:

- extremely fast
- simple to use

Disadvantages:

- results may be outdated

Database update command:

```bash
updatedb
```

Use `locate` when speed matters more than real-time accuracy.

---

---

### `>>> Lookup Commands`

Lookup commands are commands used to inspect commands, locate executables, and retrieve documentation. These commands help users understand what a command does, where it exists, and how the shell interprets it.

The most important lookup commands are:

- `which`
- `whereis`
- `whatis`
- `type`

---

#### `which` Command

The `which` command displays the path of the executable that will run when a command is entered.

```bash
which command_name
```

```bash
which python

# Output: /usr/bin/python
```

This tells you which executable is currently being used.

Useful when multiple versions of software exist.

---

#### `whereis` Command

The `whereis` command locates binary files, source files, and manual pages.

```bash
whereis command_name
```

```bash
whereis python

# Output: python: /usr/bin/python /usr/share/man/man1/python.1.gz
```

It provides broader information than `which`.

---

#### `whatis` Command

The `whatis` command gives a short description of a command.

```bash
whatis command_name
```

```bash
whatis ls

# Output: ls (1) - list directory contents
```

This is useful for quick command identification.

---

#### `type` Command

The `type` command shows how the shell interprets a command.

```bash
type command_name
```

```bash
type cd

# Output: cd is a shell builtin
```

Possible command types:

- alias
- shell builtin
- function
- executable

---

### `>>> Aliases Commands`

Alias commands are a shell feature that allows users to create custom shortcuts for existing commands or command sequences. An alias acts like a user-defined command name that expands into a longer command when executed.

The main purpose of aliases is convenience and efficiency. They reduce repetitive typing and simplify frequently used commands.

---

#### `alias` Command

The _alias_ command in Linux is used to create custom shortcuts for commands, making them easier to remember and type. This can be especially useful for long or complex commands that you need to run frequently.

The `alias` command is used to create, display, or manage aliases.

```bash
alias name='command'
```

```bash
alias ll='ls -l'

# This  creates an alias named ll that expands to the command ls -l when executed.
```

Now running:

```bash
ll

# This expands to ls -l when executed.
```

The shell expands the alias before executing the command.

##### Viewing Existing Aliases

To display all defined aliases:

```bash
alias

# This shows all active aliases in the current shell session.
```

```bash
alias ll='ls -l'
alias la='ls -a'
alias grep='grep --color=auto'
```

##### To view a specific alias:

```bash
alias ll
```

Output:

```bash
alias ll='ls -l'
```

This helps inspect how a shortcut is defined.

---

---

### `>>> User Management`

User management commands are commands used to create, manage, monitor, and control user accounts in a Linux system. Since Linux is designed as a multi-user operating system, user management is one of its most fundamental administrative concepts.

Unlike single-user operating systems where one person typically owns and controls the entire machine, Linux is built to support multiple users working on the same system simultaneously. These users may be local users, remote users connected through SSH, system service accounts, or administrative users.

Broadly, these commands fall into four categories:

- **User Information Commands** : Used to inspect current users and user identities.
- **Privilege & Access Commands** : Used to switch users or gain administrative privileges.
- **User Account Management Commands** : Used to create, modify, or delete user accounts.
- **Group Management Commands** : Used to manage groups and memberships.

---

#### _User Information Commands_

The main commands in this category are:

- `whoami`
- `who`
- `w`
- `id`
- `groups`

---

##### `whoami` Command

The **`whoami`** command is used to display the username of the currently logged-in user. It is especially useful for confirming the identity of the user under whose privileges the commands are being executed.

---

### **groups Command,**

The groups command is used to display the groups that the current user belongs to.
The **`groups`** command is used to display the list of groups that the current user is a member of. It helps in identifying the group memberships associated with the user's account.


---

### passwd Command,

The passwd command is used to change the password of the current user. The root user can also change the password of other users.

| ![][image67] |
| :----------- |
|              |

---

### who command,

The who command is used to display the users who are currently logged in.
The **`who`** command is used to display information about the users currently logged into the system. It shows details such as the username, terminal, and login time.

| ![][image68] |
| :----------- |
|              |

---

### w Command,

The w command is used to display the users who are currently logged in and what they are doing.
The **`w`** command is used to display information about the users currently logged into the system, along with details about their activity. It provides a more detailed view compared to the **`who`** command.

| ![][image69] |
| :----------- |
|              |

---

Command Utilities

**alias**:

**which**:

**whatis**:

**whereis**:

**locate**:

**type**:

---

---

## \>\>\> Date and Time Commands,

---

### **date Command,**

The **`date`** command is used to display or set the system date and time. By default, it shows the current date and time in a standard format.

| ![][image70]                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **`%Y`**: Represents the year in a 4-digit format (e.g., 2025). **`%m`**: Represents the month in a 2-digit format (e.g., 01 for January). **`%d`**: Represents the day of the month in a 2-digit format (e.g., 19). **`%H`**: Represents the hour in 24-hour format (e.g., 23 for 11 PM). **`%M`**: Represents the minute in a 2-digit format (e.g., 05 for 5 minutes past the hour). **`%S`**: Represents the second in a 2-digit format (e.g., 07 for 7 seconds past the minute). **`%A`**: Represents the full name of the weekday (e.g., Monday). **`%B`**: Represents the full name of the month (e.g., January). **`%a`**: Represents the abbreviated name of the weekday (e.g., Mon). **`%b`**: Represents the abbreviated name of the month (e.g., Jan). |

---

### **cal Command,**

The **`cal`** command is used to display a calendar in the terminal. By default, it shows the calendar of the current month.

| ![][image71] |
| :----------- |
|              |

---

### ncal Command,

The `ncal` command in Linux displays a calendar in a terminal, showing the current month or a specified month and year. It can also show the calendar for an entire year or allow customization of the format.

| ![][image72] |
| :----------- |
|              |

# \------------------------------------------------------------------------------------------

---

# Linux File System,

In Linux, the **file system** follows a unified hierarchical structure, unlike Windows, which uses drive letters (e.g., C:, D:) for different partitions. All directories and files are organized as a **single tree structure** with the **root directory (`/`)** as its base.

---

# Inodes and Links

## Inodes

An inode is an index node. It serves as a unique identifier for a specific piece of metadata on a given filesystem.

## Links

### `>>> ln` Command,

The `ln` command in Linux is used to create **links** between files. A link acts as a reference to an existing file, allowing access to the same content from different locations.

### \>\>\> Hardlinks

Hardlinks in Linux file system are multiple directory entries pointing to the same inode on a storage device.

### \>\>\> Symbolic links,

---

## FSH,

Filesystem Hierarchy Standard (FHS) in Linux/Unix
The **Filesystem Hierarchy Standard (FHS)** defines the directory structure and directory contents in Linux/Unix-like operating systems. It ensures consistency and compatibility across distributions, making it easier for developers and users to work with the filesystem.

![][image73]

/   Root directory
/bin     Essential command binaries v
/boot    Static files of the bootloader
/dev    Device files
/etc     Host-specific system configuration
/home    User home directories
/lib    Essential shared libraries and kernel modules
/media    Mount point for removable media
/mnt    Mount point for mounting a filesystem temporarily
/opt    Add-on application software packages
/proc    Virtual filesystem providing process information
/root     Home directory for the root user
/run     Run-time variable data
/sbin     Essential system binaries
/srv      Data for services provided by the system
/sys     Kernel and system information
/tmp     Temporary files
/usr     Secondary hierarchy
/var    Variable data

**Virtual Directories**:

**Volatile Directories**:

**Mount Points**:

| /bin Essential command binaries.                                                                                                                                                                                                                                                                                                                                                                                                                  |
| :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| /boot Static files of the boot loader.                                                                                                                                                                                                                                                                                                                                                                                                            |
| /dev Device files.                                                                                                                                                                                                                                                                                                                                                                                                                                |
| /etc Host specific system configuration. The**`/etc`** directory in Linux is a system-wide **configuration repository** that stores essential **text-based configuration files, startup scripts, and system settings**. It defines how the operating system, services, and applications behave.                                                                                                                                     |
| /lib Essential shared libraries and kernel modules.                                                                                                                                                                                                                                                                                                                                                                                               |
| /media  Mount points for removable devices.                                                                                                                                                                                                                                                                                                                                                                                                       |
| /mnt Mount points.                                                                                                                                                                                                                                                                                                                                                                                                                                |
| /opt Add on application software packages.                                                                                                                                                                                                                                                                                                                                                                                                        |
| /run Data relevant to running processes.                                                                                                                                                                                                                                                                                                                                                                                                          |
| /sbin Essential system binaries.                                                                                                                                                                                                                                                                                                                                                                                                                  |
| /srv Data for services.                                                                                                                                                                                                                                                                                                                                                                                                                           |
| /tmp Temporary files.                                                                                                                                                                                                                                                                                                                                                                                                                             |
| /usr Secondary hierarchy.`/usr` hierarchy The `/usr` directory contains several important subdirectories: `/usr/bin` → User commands `/usr/lib` → Libraries `/usr/local` → Local hierarchy `/usr/sbin` → Non-vital system binaries `/usr/share` → Here architectural dependent data is stored `/usr/include` → Header files included by C programs `/usr/src` → Contains Source code of various applications in linux OS |
| /var Variable Data.`/var` hierarchy `/var/cache` → Application cache data `/var/lib` → Variable state information `/var/local` → Variable data for `/usr/local /var/lock` → Lock files `/var/log` → Log files and directories `/var/run` → Data relevant to running processes `/var/tmp` → Temporary files preserved between reboots                                                                                       |

---

Sharable Folders
Linux sharable folders facilitate efficient file and data sharing among multiple network users.
Allowing streamlined collaboration, centralized storage, simplified transfer.

Static Folders
They typically store static and read-only files, such as system libraries, configuration files, and other static resources required by various applications and system processes.

Variable Folders
Var folders in Linux are directories used for storing variable data, such as logs, temporary files, cached data, and spool files.

---

## File type,

| `-` (Regular File): Stores data in the form of text, binary, or other formats like images and scripts. `d` (Directory): A container for files and other directories. `l` (Symbolic Link): A reference or shortcut to another file or directory. `c` (Character Device): Represents devices that handle data one character at a time (e.g., keyboard, mouse). `b` (Block Device): Represents devices that handle data in blocks, such as hard drives or USB devices. `s` (Socket File): Used for inter-process communication, usually between networked applications. `p` (Named Pipe): A type of file that allows communication between processes, often used in shell scripting.  ![][image74] |
| :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Regular Files, Directories, Symbolic Links, Character Devices // Character Files, Block Devices // Block Files, Named Pipes Sockets,                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |

---

In-Memory File System,

In-memory file systems are file systems where data resides in the system's memory (RAM) instead of being stored on physical storage devices like HDDs or SSDs. This design is used for speed, efficiency, and handling transient data.

`/proc` (Process Information)
`/proc` is an older, virtual filesystem in Linux that provides information about running processes and system resources. It allows users and applications to interact with the kernel and retrieve dynamic system data.

`/sys` (System Information)

`/dev` (Device Files)

`/run` (Runtime Data)

`/tmp` (Temporary Files)

---

Virtual Filesystems,

/proc

/sys

---

## Paths,

A **path** is the way a file or directory is referred to in the filesystem. It describes the traversal required to reach a specific location.

Path in linux,

| → Absolute Path  An absolute path specifies the complete traversal from the root (`/`) directory to the target file or directory. It always begins with `/`.                                                                                                                            |
| :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| → Relative Path  A**relative path** refers to a file or directory **from the current working directory**. It does not start with `/` but instead uses **relative references** like: `.` → Refers to the current directory. `..` → Refers to the parent directory. |

Navigation Commands,

---
