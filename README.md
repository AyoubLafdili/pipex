<div align="center">

# pipex

**A C program that reproduces shell pipes: `< file1 cmd1 | cmd2 > file2`.**

[![Language](https://img.shields.io/badge/Language-C-555555?style=flat-square)](#)
[![Platform](https://img.shields.io/badge/Platform-Unix-555555?style=flat-square)](#)
[![School](https://img.shields.io/badge/School-1337_·_42_Network-000000?style=flat-square)](#)
[![Status](https://img.shields.io/badge/Status-Completed-555555?style=flat-square)](#)

</div>

---

## 01 / Overview

`pipex` is a solo project from the 1337 Common Core. It recreates how the shell connects commands with a pipe.

This command:

```bash
./pipex infile "ls -l" "wc -l" outfile
```

behaves exactly like:

```bash
< infile ls -l | wc -l > outfile
```

**Bonus features**

- Any number of commands: `cmd1 | cmd2 | ... | cmdN`
- `here_doc` mode, which works like `<<` and `>>` in the shell

## 02 / Objectives

- Understand how pipes connect processes
- Create processes with `fork` and run programs with `execve`
- Redirect input and output with `dup2`
- Find commands in the `PATH` variable
- Handle errors the same way the shell does

## 03 / Technical Stack

| Technology | Purpose |
|:-----------|:--------|
| C | Core implementation |
| POSIX API | `fork`, `pipe`, `dup2`, `execve`, `wait` |
| libft | My own C library |
| Make | Build system |

## 04 / Project Structure

```text
pipex/
├── mandatory/      # Two commands, one pipe
│   ├── pipex.c         # Entry point
│   ├── execution.c     # fork, dup2, execve
│   ├── parce_cmd.c     # Splits a command and finds it in PATH
│   └── check_file.c    # Opens the input and output files
├── bonus/          # Multiple pipes + here_doc
├── libft/
└── Makefile
```

## 05 / How It Works

```text
infile ──▶ cmd1 ──▶ pipe ──▶ cmd2 ──▶ outfile
```

- **Find the command:** reads `PATH` from the environment and checks each folder until the program is found.
- **Create a pipe** to connect the two commands.
- **Fork a child for each command.** Each child uses `dup2` to plug its input and output into the right file or pipe end, closes everything else, then calls `execve`.
- **Wait** for all children to finish.

**Bonus**

- **Multiple pipes:** the same steps run in a loop, with one pipe between each pair of commands.
- **here_doc:** the input is read line by line until the `LIMITER` word, then sent into the first command. The output file is opened in append mode (`>>`).

## 06 / Installation

**Requirements:** `cc`, `make`, a Unix system

```bash
git clone git@github.com:AyoubLafdili/pipex.git
cd pipex
make            # builds pipex
make bonus      # builds pipex_bonus
```

## 07 / Usage

**Mandatory**

```bash
./pipex infile "grep a1" "wc -l" outfile
# same as: < infile grep a1 | wc -l > outfile
```

**Bonus: multiple pipes**

```bash
./pipex_bonus infile "cat" "grep a1" "wc -w" outfile
# same as: < infile cat | grep a1 | wc -w > outfile
```

**Bonus: here_doc**

```bash
./pipex_bonus here_doc EOF "cat" "wc -l" outfile
# same as: cat << EOF | wc -l >> outfile
```

Errors look like the shell's:

```text
$ ./pipex nofile "cat" "wc -l" outfile
pipex: no such file or directory: nofile
$ ./pipex infile "nosuchcmd" "wc -l" outfile
pipex: command not found: nosuchcmd
```

## 08 / Testing

There are no automated tests. Compare each `pipex` run with the same shell command and check that both output files match. Useful cases: a missing input file, an unknown command, an output file without write permission, and an empty `PATH`.

## 09 / Challenges

- **Closing file descriptors:** every child gets a copy of every open pipe end. If one isn't closed, the next command never sees end-of-file and waits forever.
- **Finding commands:** a command can be a plain name (`ls`), a relative path or an absolute path, and each case has to be handled differently.
- **Matching shell errors:** the program should fail the way the shell does, for example still running the second command when the input file is missing.

## 10 / Resources

- `man 2 pipe`, `man 2 fork`, `man 2 dup2`, `man 2 execve`, `man 2 waitpid`

**Book:** [*The Linux Programming Interface*](https://broman.dev/download/The%20Linux%20Programming%20Interface.pdf) by Michael Kerrisk. Chapters used for this project:

| Topic | Chapters |
|:------|:---------|
| File I/O | 4 · The Universal I/O Model, 5 · Further Details (`dup2`) |
| Processes | 24 · Process Creation, 25 · Process Termination, 26 · Monitoring Child Processes, 27 · Program Execution |
| Pipes | 44 · Pipes and FIFOs |

## 11 / Author

<img src="https://images.weserv.nl/?url=github.com/AyoubLafdili.png&w=96&h=96&fit=cover&mask=circle" width="32" align="center" alt=""> &nbsp;**Ayoub Lafdili** · 1337 Coding School · 42 Network

[@AyoubLafdili](https://github.com/AyoubLafdili)

---

<div align="center">

<sub>pipex · 1337 Coding School · 42 Network</sub>

</div>
