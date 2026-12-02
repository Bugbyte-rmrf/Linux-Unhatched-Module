# Linux Permissions

## 1. What Are Permissions?

Permissions determine how different users can interact with files and directories in Linux.

They control whether a user can:

- Read a file or directory.
- Modify a file or directory.
- Execute a file or access a directory.

When you use the `ls -l` command, Linux displays permission information alongside other details about the file.

For this example, we'll use a script named `hello.sh` located in the `Documents` directory.

## 2. Viewing File Permissions

First, navigate to the `Documents` directory:

```bash
cd ~/Documents
```

Then, list the details of `hello.sh`:

```bash
ls -l hello.sh
```

Example output:

<img width="489" height="61" alt="ls -l hello" src="https://github.com/user-attachments/assets/dd3c6483-7c5d-45ae-ad85-0d5f44128a5a" />

The first part of this output contains the file type and permissions:

```text
-rw-r--r--
```

Let's break this down.

## 3. Understanding the Permission Fields

### 3.1 File Type

The first character indicates the type of file.

| Character | Meaning |
|---|---|
| `-` | Regular file |
| `d` | Directory |

In our example:

```text
-rw-r--r--
^
```

The first character is `-`, meaning `hello.sh` is a regular file.

If the first character were `d`, the item would be a directory.

### 3.2 Permission Groups

After the file type character, Linux displays nine permission characters.

These are divided into three groups of three:

```text
-rw-r--r--
 ├─┤├─┤├─┤
  U  G  O
```

Each group applies to a different category of user:

1. **User (Owner):** The user who owns the file.
2. **Group:** Users who belong to the group that owns the file.
3. **Other:** Everyone who is neither the file owner nor a member of the owning group.

### 3.3 User (Owner)

The first group of three permissions belongs to the user who owns the file.

```text
-rw-r--r--
 ├─┤
  rw-
```

The file owner can read and write the file but cannot execute it.

You can identify the owner in the long listing output:

```text
-rw-r--r-- 1 sysadmin sysadmin 647 Dec 20 2017 hello.sh
              ^^^^^^^
                Owner
```

In this example, `sysadmin` owns the file.

If your current account is the file owner, the first permission group applies to you. The group and other permissions do not affect your access.

### 3.4 Group

The second group of three permissions applies to members of the group that owns the file.

```text
-rw-r--r--
    ├─┤
     r--
```

Members of the owning group can read the file but cannot write to or execute it.

The group owner can also be identified in the long listing:

```text
-rw-r--r-- 1 sysadmin sysadmin 647 Dec 20 2017 hello.sh
                      ^^^^^^^
                        Group
```

In this example, the owning group is also named `sysadmin`.

If you are not the file owner but belong to its owning group, the group permissions apply to you.

### 3.5 Other

The final group of three permissions applies to everyone else.

```text
-rw-r--r--
       ├─┤
        r--
```

These are users who are neither the file owner nor members of the owning group.

In our example, other users can read the file but cannot write to or execute it.

## 4. The Three Permission Types

Linux has three basic permission types:

- `r` — Read
- `w` — Write
- `x` — Execute

Their effects depend on whether they are applied to a file or a directory.

### 4.1 Read (`r`)

**For files:**

Read permission allows a user to view or copy the file's contents.

**For directories:**

Read permission allows a user to list the directory's contents.

Without execute permission on the directory, the user cannot access its entries in the usual way. With execute permission, a detailed listing using `ls -l` is possible.

### 4.2 Write (`w`)

**For files:**

Write permission allows a user to modify or overwrite the file's contents.

**For directories:**

Write permission allows a user to add or remove files within the directory.

For directory write permission to work as intended, the user must also have execute permission on that directory.

### 4.3 Execute (`x`)

**For files:**

Execute permission allows a file to be run as a program or process.

Script files also require read permission to be interpreted and executed.

**For directories:**

Execute permission allows a user to access entries inside the directory and change into it, provided the parent directories also allow access.

## 5. File Permissions vs. Directory Permissions

The same permission letters have different meanings depending on whether they apply to a file or directory.

| Permission | On a File | On a Directory |
|---|---|---|
| `r` Read | Read or copy file contents | List directory contents |
| `w` Write | Modify or overwrite file contents | Add or remove entries |
| `x` Execute | Run the file | Access entries and enter the directory |

Remember: directory permissions control access to the directory and its entries, not simply the contents of files inside it.

## 6. Understanding Which Permissions Apply

Consider this example:

```text
-r--rw-rwx. 1 sysadmin staff 999 Apr 10 2013 /home/sysadmin/test
```

The permission groups are:

```text
-r--rw-rwx
 ├─┤├─┤├─┤
  U  G  O
```

| Category | Permissions | Access |
|---|---|---|
| User (`sysadmin`) | `r--` | Read only |
| Group (`staff`) | `rw-` | Read and write |
| Other | `rwx` | Read, write, and execute |

An important detail: **Linux does not simply give a user whichever permission group provides the most access.**

It checks the categories in order:

1. Is the user the file owner? If yes, apply the user permissions.
2. Otherwise, is the user a member of the owning group? If yes, apply the group permissions.
3. Otherwise, apply the other permissions.

This means that `sysadmin`, the owner of the example file, only has read permission (`r--`).

Even if `sysadmin` is also a member of the `staff` group, the group permissions do not apply. Once Linux identifies the user as the file owner, it uses the owner permission group.

This is why understanding file ownership and permission categories is important.


