# Changing File Ownership

## 1. Introduction to File Ownership

In Linux, the user who creates a file initially becomes its owner.

Every file and directory has two important ownership fields:

- **User owner:** The user account that owns the file.
- **Group owner:** The group associated with the file.

You can see both fields when using:

```bash
ls -l
```

For example:

```text
-rwxr--r-- 1 sysadmin sysadmin 647 Dec 20 2017 hello.sh
```

In this example:

- The user owner is `sysadmin`.
- The group owner is `sysadmin`.

The `chown` command is used to change the ownership of files and directories.

## 2. Understanding the `chown` Command

The general syntax for changing the user owner is:

```bash
chown [OPTIONS] [OWNER] FILE
```

The arguments mean:

| Part | Meaning |
|---|---|
| `chown` | Change file ownership |
| `[OPTIONS]` | Optional settings that modify the command's behavior |
| `[OWNER]` | The new user owner |
| `FILE` | The file whose ownership is changing |

For example:

```bash
chown root hello.sh
```

This changes the user owner of `hello.sh` to `root`.

### 2.1 Who Can Change Ownership?

Changing the user owner of a file requires administrative privileges.

A regular user cannot change the user owner of a file, even if they own that file themselves.

For example, if `sysadmin` owns `hello.sh`, they cannot normally transfer ownership to another user using `chown` without administrative privileges.

The `sudo` command can be used to run `chown` with administrative privileges.

An important distinction:

- **Changing the user owner:** Requires administrative privileges.
- **Changing the group owner:** Can be done by root or by the file owner, provided the owner is a member of the target group.

## 3. Follow Along: Changing File Ownership

Let's use the `Documents` directory and the `hello.sh` script from our previous lessons.

First, navigate to the directory:

```bash
cd ~/Documents
```

### 3.1 View Current Ownership

List the files:

```bash
ls -l
```

Example output:

<img width="484" height="321" alt="ls -l ownership" src="https://github.com/user-attachments/assets/170f8b62-a594-4b41-91dc-5ded5f25a0c7" />

Notice that the third and fourth columns contain the user owner and group owner.

In this example, the files are owned by the `sysadmin` user and the `sysadmin` group.

### 3.2 Change the User Owner to Root

We want to change the user owner of `hello.sh` from `sysadmin` to `root`.

Run:

```bash
sudo chown root hello.sh
```

You may be prompted for your password.

<img width="495" height="34" alt="sudo chown" src="https://github.com/user-attachments/assets/b01d3bbd-9297-4f8b-8676-e9466cd1052b" />


The `sudo` command gives the `chown` command the administrative privileges it needs to change the user owner.

The command normally produces no output when successful.

### 3.3 Verify the Ownership Change

Use `ls -l` with the filename to inspect the result:

```bash
ls -l hello.sh
```

Example output:

<img width="495" height="34" alt="ls -l helloo" src="https://github.com/user-attachments/assets/0c536076-cece-4f08-9aec-25ea02c55d81" />

Compare the ownership fields:

**Before:**

```text
-rwxr--r-- 1 sysadmin sysadmin 647 hello.sh
```

**After:**

```text
-rwxr--r-- 1 root sysadmin 647 hello.sh
```

The user owner has changed from `sysadmin` to `root`.

The group owner remains `sysadmin`.

This demonstrates that changing the user owner does not automatically change the group owner.

## 4. Consider This: Why Can the Script No Longer Execute?

Try executing the script:

```bash
./hello.sh
```

You may receive an error:

```text
-bash: ./hello.sh: Permission denied
```

Why does this happen?

Look at the permissions:

```text
-rwxr--r--
```

The permission groups are:

| Category | Permissions |
|---|---|
| User (`root`) | `rwx` |
| Group (`sysadmin`) | `r--` |
| Other | `r--` |

Previously, `sysadmin` owned the file and therefore received the owner's permissions:

```text
rwx
```

Now that `root` owns the file, `sysadmin` is no longer the owner.

The current user, `sysadmin`, belongs to the `sysadmin` group. Therefore, the group permissions apply:

```text
r--
```

These permissions allow reading but do not allow execution.

**Important:** Changing ownership can change which permission group applies to a user, even when the permission characters themselves remain unchanged.

## 5. Execute the Script with Administrative Privileges

Since the root user owns the file and has execute permission, you can run the script with administrative privileges:

```bash
sudo ./hello.sh
```

Output:

```text
--------------
( Hello World! )
--------------
```

The script now runs successfully because `sudo` executes it with root privileges.

## 6. Important Concepts to Remember

- The creator of a file initially becomes its owner.
- `chown` changes file or directory ownership.
- Changing the user owner requires administrative privileges.
- A regular file owner can change the group owner to a group they belong to.
- Changing ownership does not automatically change the permission characters.
- Changing ownership can affect which permission group applies to a user.
- `sudo` can be used to execute commands with administrative privileges.


