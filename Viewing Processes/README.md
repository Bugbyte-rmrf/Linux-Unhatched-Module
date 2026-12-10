# Viewing Processes

## What Is a Process?

Whenever you run a command or start a program in Linux, the operating system creates something called a **process**.

A process is an instance of a running program.

For example, when you open a terminal and execute:

```bash
ls
```

Linux creates a process to execute the `ls` command.

Every process runs with certain permissions and privileges. These are generally determined by the user who started the process.

This means that:

- Regular users, such as `sysadmin`, generally have control over their own processes.
- Regular users generally cannot control processes belonging to other users.
- Administrators, such as `root`, have permission to manage processes belonging to other users as well.

This separation helps protect the system by preventing ordinary users from interfering with other users' activities.

## The `ps` Command

The `ps` command is used to display information about running processes.

Its general syntax is:

```bash
ps [OPTIONS]
```

By default, `ps` displays processes associated with the current terminal.

For example:

```bash
ps
```

Example output:

<img width="488" height="59" alt="ps" src="https://github.com/user-attachments/assets/e8d8edfb-02f6-48a1-8fd8-d8a8ed019ff6" />

The output contains four columns:

### Understanding the Output

| Column | Meaning |
|---|---|
| `PID` | Process ID. A unique number identifying the process. |
| `TTY` | The terminal associated with the process. |
| `TIME` | The total CPU time used by the process. |
| `CMD` | The command that started the process. |

Let's look at each one in more detail.

**1. PID — Process ID**

Every process is assigned a unique process identifier, or PID.

For example:

```text
80
94
```

These numbers identify individual processes and are useful when you need to manage a particular process.

**2. TTY — Terminal**

The TTY column identifies the terminal associated with the process.

For example:

```text
pts/0
```

This indicates a pseudo-terminal session.

A `?` in this column generally means the process is not associated with a terminal.

**3. TIME — Processor Time**

This column displays the total amount of CPU time consumed by the process.

For example:

```text
00:00:00
```

This represents the processor time used by the process, not necessarily how long the process has been running.

**4. CMD — Command**

This column identifies the command or program that started the process.

In the example:

```text
bash
ps
```

- `bash` is the shell running in the terminal.
- `ps` is the command used to display the process list.

Notice that `ps` appears in its own output. This is because running the `ps` command creates a process too.

## Viewing All Processes

By default, `ps` only displays processes associated with the current terminal.

However, you may want to see every process running on the system, including processes started by other users and background system services.

To do this, use the `-e` option:

```bash
ps -e
```

Example output:

<img width="488" height="145" alt="ps -e" src="https://github.com/user-attachments/assets/9e00230f-1122-4f18-8d0a-3ee07b5a2c9a" />

You can now see processes that are not running directly inside your terminal.

Some examples include:

- `init` — A system initialization process.
- `rsyslogd` — A system logging service.
- `cron` — A service that runs scheduled tasks.
- `sshd` — A service that provides SSH connections.
- `named` — A DNS server process.

Many system services run in the background without being attached to a terminal.

## Viewing Detailed Process Information

The `-e` option displays all processes, but you may want additional information about each one.

The `-f` option displays processes in a fuller format.

You can combine it with `-e`:

```bash
ps -ef
```

Example output:

<img width="488" height="145" alt="ps -ef" src="https://github.com/user-attachments/assets/eadca2c1-ce81-492e-9704-9ad095639177" />

The full-format output includes additional columns.

| Column | Meaning |
|---|---|
| `UID` | The user who owns or is running the process. |
| `PID` | Process ID. |
| `PPID` | Parent Process ID — the PID of the process that started this process. |
| `C` | CPU utilization information used by the process listing. |
| `STIME` | The time the process started. |
| `TTY` | The terminal associated with the process. |
| `TIME` | Total CPU time used by the process. |
| `CMD` | The command, including its options and arguments. |

### Understanding Parent Processes

One particularly useful column is `PPID`.

Every process generally has a parent process, which is the process that created it.

For example:

```text
UID        PID  PPID  CMD
sysadmin    79    69  -bash
sysadmin    95    79  ps -ef
```

Here:

- The `bash` process has a PID of `79`.
- The `ps -ef` process has a PID of `95`.
- The `ps -ef` process has a PPID of `79`.

This tells us that the `ps -ef` command was started by the `bash` shell.

### Understanding the Full Command

Notice the final line:

```text
sysadmin    95    79  0 19:43 pts/0  00:00:00 ps -ef
```

The `CMD` column displays:

```text
ps -ef
```

This shows not only the command name but also the options used to execute it.

This is useful when investigating how a particular process was started.
