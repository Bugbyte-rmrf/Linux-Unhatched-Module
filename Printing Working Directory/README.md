# Printing Working Directory

## 1. What Is the Working Directory?

When using Linux, you are always located somewhere within the computer's filesystem.

The **working directory** is simply the directory (folder) you are currently working in.

Sometimes, you may need to know your current location, especially when navigating between different folders or working with files.

Linux provides a command for this: `pwd`.

## 2. Understanding the `pwd` Command

The `pwd` command stands for **Print Working Directory**.

It displays the full path of the directory you are currently in.

Basic syntax:

```bash
pwd [OPTIONS]
```

Let's try it:

```bash
pwd
```

Example output:

<img width="499" height="33" alt="pwd" src="https://github.com/user-attachments/assets/11b01ca4-bdce-4c02-a238-61ab545985d5" />


This tells us that the current user is working inside the `sysadmin` directory, which is located inside the `home` directory.

In this example:

- `/` represents the root directory.
- `home` is a directory inside the root directory.
- `sysadmin` is the user's home directory.

Therefore, `/home/sysadmin` is the full path to the current working directory.

## 3. Why Is It Called "Print" Working Directory?

The word **print** might make you think that the command sends something to a physical printer.

However, that's not what happens here.

In the early days of computing, command-line output was often sent to physical printers. Later, video displays replaced this method because they could display information more quickly.

The word *print* remained part of computing terminology.

Today, when you run `pwd`, the result is simply displayed on your screen.

## 4. Understanding the Home Directory Symbol (`~`)

You may have noticed that the Linux terminal prompt sometimes displays a tilde (`~`) instead of the full directory path.

For example:

```bash
sysadmin@localhost:~$
```

The `~` symbol represents the current user's home directory.

For the `sysadmin` user, this is:

```text
/home/sysadmin
```

Therefore, these two paths refer to the same location:

```text
~
```

```text
/home/sysadmin
```

The terminal uses `~` as a convenient shortcut when displaying the home directory in the command prompt.

## 5. The Terminal Prompt Shows Your Location

Many Linux terminal environments display your current working directory directly in the command prompt.

For example:

```bash
sysadmin@localhost:~$
```

Here, the `~` indicates that the user is currently in their home directory.

After moving to another directory, the prompt may change.

For example:

```bash
sysadmin@localhost:/etc/calendar$
```

This indicates that the current working directory is:

```text
/etc/calendar
```

The terminal prompt can therefore help you identify your current location without having to run `pwd` every time.

However, you can always use `pwd` to confirm the full path.

## 6. Practical Examples

**Check your location after moving to another directory**

Suppose you move to `/etc/calendar`.

Your prompt may look like this:

```bash
sysadmin@localhost:/etc/calendar$
```

You can confirm your location by running:

```bash
pwd
```

Output:

```text
/etc/calendar
```

Both the prompt and the `pwd` command indicate your current working directory.

