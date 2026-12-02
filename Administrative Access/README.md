# Administrative Access

## 1. What Is Administrative Access?

Linux has different user accounts, and not every user has permission to perform every task.

Some commands deal with sensitive information or important parts of the system, such as:

- Passwords and user accounts.
- System hardware.
- System configuration.
- Other administrative operations.

Allowing every user to execute these commands could put the system at risk.

To protect the system, Linux restricts access to certain operations.

The **root user** is the system's administrator account. It has special privileges that allow it to perform administrative tasks that regular users cannot normally perform.

There are two important commands used to access administrative privileges:

- `su` — Switches to another user account.
- `sudo` — Executes a specific command with elevated privileges.

Let's explore each one.

## 2. The `su` Command

The `su` command stands for **Switch User** (also commonly described as substitute user).

It allows you to temporarily act as another user by creating a new shell.

A **shell** is a program that provides a text-based interface where you can type commands and interact with the operating system.

Basic syntax:

```bash
su [OPTIONS] [USERNAME]
```

You can specify the username of the account you want to switch to.

If you don't specify a username, Linux assumes you want to switch to the `root` account.

This gives you access to the root user's administrative privileges.

### 2.1 Using the Login Shell Option

When using `su`, it is recommended to use the login shell option.

This ensures that the new shell is fully configured using the settings and environment of the user you are switching to.

There are three equivalent ways to specify this option:

```bash
su -
```

```bash
su -l
```

```bash
su --login
```

All three commands switch to the root account by default and start a login shell.

### 2.2 Switching to the Root User

Let's try switching from the regular `sysadmin` account to the root account.

Run:

```bash
su -
```

Linux will request the root account's password.

Example:

<img width="489" height="45" alt="su -" src="https://github.com/user-attachments/assets/591365df-8622-4c39-b333-4a51caca0c22" />

**Important:** When entering a password in the Linux terminal, the characters will not be displayed. You won't see letters, numbers, or even asterisks. This is a normal security feature.

After successfully entering the password, you will switch to the root account.

Notice that the terminal prompt has changed:

Before:

```bash
sysadmin@localhost:~$
```

After:

```bash
root@localhost:~#
```

The prompt now identifies you as `root`.

The `#` symbol commonly indicates a root shell, while `$` commonly indicates a regular user's shell.

### 2.3 Returning to Your Regular User Account

Once you have finished performing administrative tasks, you can leave the root shell by using the `exit` command.

Run:

```bash
exit
```

Example:

<img width="489" height="45" alt="exit" src="https://github.com/user-attachments/assets/0cd81678-c768-4202-b7ae-86ccfa5195d7" />

You are now back in the `sysadmin` account.

**Remember:** When you use `su -`, you enter a new shell as another user. The `exit` command closes that shell and returns you to the previous account.

## 3. Practical Example: Running a Restricted Command

In the course virtual machines, the `sl` command (Steam Locomotive) has been configured to require administrative access.

If you try to execute it as the regular `sysadmin` user, it will fail.

Example:

```bash
sl
```

Possible output:

```text
-bash: /usr/bin/sl: Permission denied
```

This happens because the regular user does not have permission to execute the command in this particular course environment.

To run it, first switch to the root account:

```bash
su -
```

Enter the root password when prompted.

Then execute:

```bash
sl
```

The command should now run with administrative privileges.

When finished, return to your regular account:

```bash
exit
```

This demonstrates how switching to the root account allows you to execute commands that require administrative access.

## 4. The `sudo` Command

Another way to execute commands with administrative privileges is by using `sudo`.

The `sudo` command allows a user to execute a specific command as another user, without opening a new shell.

By default, `sudo` executes the command as the `root` user.

Basic syntax:

```bash
sudo [OPTIONS] COMMAND
```

Instead of switching to the root account first, you simply place `sudo` before the command you want to execute.

For example:

```bash
sudo sl
```

This tells Linux to execute the `sl` command with administrative privileges.

### 4.1 Using `sudo` to Execute a Command

Let's use the same `sl` example.

As the regular `sysadmin` user, enter:

```bash
sudo sl
```

Linux may ask for your password.

Once authenticated, the command executes with root privileges.

An important detail is that your terminal prompt does not change.

You remain logged in as:

```bash
sysadmin@localhost:~$
```

This is because `sudo` only provides elevated privileges for the specified command. It does not switch your entire terminal session to the root account.

### 4.2 Why Is `sudo` Useful?

Using `sudo` has an important security advantage.

It reduces the risk of accidentally running unrelated commands with administrative privileges.

Compare the two approaches:

**Using `su`:**

```bash
su -
```

You switch into the root account and subsequent commands run with root privileges until you exit that shell.

**Using `sudo`:**

```bash
sudo sl
```

Only the specified command is executed with elevated privileges.

Once the command finishes, you remain a regular user.

This makes it easier to control when administrative privileges are being used. This is an advantage as it reduces the risk that a user accidentally executes a command as root. 

The intention to execute a command is clear; the command is executed as root if prefixed with the sudo command. 

### 4.3 Running Commands as Another User

Although `sudo` normally executes commands as root, it can also execute commands as another user.

To specify a different user account, use the `-u` option.

The `-u` option allows you to specify which user should execute the command.







