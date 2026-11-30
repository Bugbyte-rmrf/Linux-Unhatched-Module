
# Changing Directories

## 1. Understanding Directories

Before learning how to move around Linux, let's understand how the filesystem is organized.

Files are used to store information such as:

- Text documents.
- Images and graphics.
- Programs and applications.
- Other types of data.

**Directories** are used to organize and store files and other directories. You can think of them as folders on Windows or macOS.

Linux organizes directories in a hierarchical structure, meaning directories can contain other directories, which can contain even more directories.

This creates a tree-like structure.

At the top of this structure is the **root directory**, represented by `/`.

Every other directory and file exists somewhere underneath it.

## 2. Understanding Your Starting Location

When you start a fresh virtual machine in this course, you are logged in as the `sysadmin` user.

You begin inside your home directory:

```text
/home/sysadmin
```

The home directory is where a user normally stores personal files and folders.

For example, it may contain:

```text
/home/sysadmin
├── Desktop
├── Documents
├── Downloads
├── Music
├── Pictures
└── Videos
```

Your exact folders may differ depending on the system.

## 3. The `cd` Command

To move between directories in Linux, we use the `cd` command.

`cd` stands for **Change Directory**.

Basic syntax:

```bash
cd [OPTIONS] [PATH]
```

The path tells Linux where you want to go.

For example, suppose you are currently inside your home directory and want to enter the `Documents` directory.

Run:

```bash
cd Documents
```

Your terminal prompt may change from:

```bash
sysadmin@localhost:~$
```

To:

```bash
sysadmin@localhost:~/Documents$
```

<img width="499" height="33" alt="cd Documents" src="https://github.com/user-attachments/assets/16287f94-a71e-4935-b67c-2ac1a2906e44" />

You have successfully moved into the `Documents` directory.

Remember, you can use `pwd` to confirm your current location:

```bash
pwd
```

Example output:

```text
/home/sysadmin/Documents
```

## 4. Understanding the Root Directory (`/`)

Linux has a top-level directory called the **root directory**.

It is represented by a forward slash:

```text
/
```

Think of the root directory as the starting point of the entire Linux filesystem.

Unlike Windows or macOS, Linux organizes its filesystem under this single root directory.

To move directly to the root directory, run:

```bash
cd /
```

Your terminal prompt may now look like this:

<img width="499" height="33" alt="cd " src="https://github.com/user-attachments/assets/7f00e9ae-1a80-460b-8e6e-8df48b28a6da" />


This means you are currently inside the root directory.

## 5. What Is a Path?

A **path** describes the location of a file or directory within the filesystem.

For example:

```text
/home/sysadmin
```

This path tells Linux how to locate the `sysadmin` directory:

1. Start at the root directory `/`.
2. Enter the `home` directory.
3. Enter the `sysadmin` directory.

Directories in a path are separated using the forward slash `/`.

You can think of a path as a set of directions telling you how to reach a particular location.

There are two main types of paths in Linux:

- Absolute paths.
- Relative paths.

Let's look at each one.

## 6. Absolute Paths

An **absolute path** describes the exact location of a file or directory, starting from the root directory.

An absolute path always begins with `/`.

For example:

```text
/home/sysadmin
```

This is an absolute path because it starts at the root directory and specifies the complete route to the `sysadmin` directory.

To move to this location, use:

```bash
cd /home/sysadmin
```

It doesn't matter which directory you are currently in. Linux will follow the specified path from the root directory.

For example, if you are currently here:

```bash
sysadmin@localhost:/$
```

You can run:

```bash
cd /home/sysadmin
```

Your prompt should change to:

<img width="499" height="33" alt="cd home sysadmin" src="https://github.com/user-attachments/assets/2779e9bb-8ea5-4a9f-90f6-87b5bf57fb58" />

You can confirm your location with:

```bash
pwd
```

Output:

<img width="499" height="33" alt="pwd sysadmin" src="https://github.com/user-attachments/assets/09df32c5-d8ff-49a9-add0-d12020e5fd56" />


**Important:** An absolute path always starts from `/`, regardless of your current location.

## 7. Relative Paths

A **relative path** describes the location of a file or directory starting from your current working directory.

Unlike absolute paths, relative paths do not begin with `/`.

For example, if you are currently inside:

```text
/home/sysadmin
```

And want to enter the `Documents` directory, you can simply run:

```bash
cd Documents
```

Here, `Documents` is a relative path because Linux looks for that directory starting from your current location.

### Example: Moving Between Nested Directories

Imagine you are currently inside:

```text
/home/sysadmin/Documents
```

Inside `Documents`, there is a directory called `School`, and inside `School`, there is another directory called `Art`.

The directory structure looks like this:

```text
Documents
└── School
    └── Art
```

You want to move directly into the `Art` directory.

You can use the following relative path:

```bash
cd School/Art
```

Let's break it down:

- `School` tells Linux to enter the `School` directory.
- `/` separates the directory names.
- `Art` tells Linux to enter the `Art` directory.

Confirm your location:

```bash
pwd
```

Output will be:

<img width="499" height="60" alt="relative" src="https://github.com/user-attachments/assets/1de7173c-1771-4136-bd52-2937cfc2da31" />

Notice that `pwd` displays the full absolute path, even though you used a relative path to get there.

### Using Multiple `cd` Commands

You don't always have to specify the entire relative path in one command.

You can achieve the same result by entering each directory separately:

```bash
cd School
cd Art
```

Both approaches take you to:

```text
/home/sysadmin/Documents/School/Art
```

**Remember:** Relative paths start from wherever you are currently located.

## 8. Useful Directory Shortcuts

Linux provides some special characters that make navigating the filesystem easier.

Three important shortcuts are:

- `..` — Parent directory.
- `.` — Current directory.
- `~` — Home directory.

Let's explore each one.

### The `..` Shortcut: Move Up One Directory

The two dots (`..`) represent the **parent directory**, which is the directory immediately above your current location.

For example, suppose you are currently inside:

```text
/home/sysadmin/Documents/School/Art
```

Your directory structure looks like this:

```text
Documents
└── School
    └── Art
```

To move one directory higher, from `Art` back to `School`, run:

```bash
cd ..
```

Your new location becomes:

<img width="492" height="33" alt="cd " src="https://github.com/user-attachments/assets/ffa99a35-7920-45f2-99a4-b607b0fefe34" />


You can confirm this using:

```bash
pwd
```

Output:

```text
/home/sysadmin/Documents/School
```

You can also use `cd ..` repeatedly to move further up the directory structure.

For example:

```bash
cd ..
cd ..
```

Starting from `Art`, these two commands would take you back to:

```text
/home/sysadmin
```

### The `.` Shortcut: Current Directory

A single dot (`.`) represents your **current working directory**.

For example, if you are inside:

```text
/home/sysadmin/Documents
```

Then `.` represents:

```text
/home/sysadmin/Documents
```

For the `cd` command, this shortcut isn't particularly useful because running:

```bash
cd .
```

simply keeps you in the same directory.

However, the `.` shortcut becomes useful with other Linux commands, which we'll explore in later sections.

### The `~` Shortcut: Home Directory

The tilde (`~`) represents the home directory of the currently logged-in user.

For the `sysadmin` user, the home directory is:

```text
/home/sysadmin
```

This means you can return to your home directory from almost anywhere in the filesystem by running:

```bash
cd ~
```

For example, if you are currently here:

```text
/home/sysadmin/Documents/School
```

Run:

```bash
cd ~
```

Your terminal prompt should change to:

<img width="492" height="33" alt="cd ~" src="https://github.com/user-attachments/assets/a4394990-a769-421f-9dcb-a8b3e0a1c399" />

Confirm your location:

```bash
pwd
```

Output:

```text
/home/sysadmin
```

This is a convenient way to return home without typing the full path.

## 9. Absolute Paths vs. Relative Paths

Let's compare the two types of paths.

| Feature | Absolute Path | Relative Path |
|---|---|---|
| Starting point | Root directory `/` | Current directory |
| Begins with `/` | Yes | No |
| Depends on current location | No | Yes |
| Example | `/home/sysadmin/Documents` | `Documents` |

Think of it this way:

- **Absolute path:** Gives you the complete address of a location.
- **Relative path:** Gives you directions from where you currently are.

Both are useful, and you will use them regularly when working with Linux.
