# Changing File Permissions

## 1. Introduction to `chmod`

The `chmod` command is used to change the permissions of files and directories in Linux.

Only the root user or the owner of a file can normally change its permissions.

The name `chmod` comes from the words **change mode**.

Why mode instead of permission?

Historically, permissions were referred to as *modes of access*. Therefore, `chmod` means change the modes of access.

## 2. Two Methods of Changing Permissions

Linux provides two main methods for changing permissions with `chmod`:

1. **Symbolic method:** Uses letters and symbols to specify which permissions to change.
2. **Octal (numeric) method:** Uses numbers to represent permissions.

The symbolic method is useful when you want to change a particular permission without having to specify every permission group.

The octal method requires understanding the numeric value of each permission and specifying the permission settings for user, group, and other.

## 3. The Symbolic Method

The general syntax is:

```bash
chmod [<SET><ACTION><PERMISSIONS>]... FILE
```

This syntax can be broken into three parts:

- **SET:** Which user category should be affected?
- **ACTION:** What change should be made?
- **PERMISSIONS:** Which permission should be changed?

Let's look at each part.

### 3.1 Permission Sets

First, specify which category of users you want to change permissions for.

| Symbol | Meaning |
|---|---|
| `u` | User: The owner of the file |
| `g` | Group: Members of the owning group |
| `o` | Others: Everyone else |
| `a` | All: User, group, and others |

For example:

- `u` affects the file owner.
- `g` affects the owning group.
- `o` affects everyone else.
- `a` affects all three categories.

### 3.2 Action Symbols

Next, specify what action should be performed.

| Symbol | Meaning |
|---|---|
| `+` | Add the permission |
| `=` | Set the permissions to exactly what is specified |
| `-` | Remove the permission |

Examples:

- `u+x` adds execute permission for the owner.
- `g-w` removes write permission from the group.
- `o=r` sets the permissions for others to read only.

**Important:** The `=` symbol replaces the existing permissions for the selected category with exactly the permissions specified.

For example, `u=r` means the owner will have read permission only. Any existing write or execute permissions for the owner will be removed.

### 3.3 Permission Types

Finally, specify which permission you want to add, remove, or set.

| Symbol | Permission |
|---|---|
| `r` | Read |
| `w` | Write |
| `x` | Execute |

You can specify more than one permission at a time.

For example:

```bash
chmod u+rw FILE
```

This adds read and write permissions for the file owner.

### 3.4 Putting It All Together

The symbolic method follows this structure:

```bash
chmod [SET][ACTION][PERMISSIONS] FILE
```

For example:

```bash
chmod u+x hello.sh
```

This means:

| Part | Value | Meaning |
|---|---|---|
| Command | `chmod` | Change permissions |
| Set | `u` | Target the file owner |
| Action | `+` | Add a permission |
| Permission | `x` | Execute |
| File | `hello.sh` | The file being changed |

In plain English:

**Add execute permission for the owner of `hello.sh`.**

## 4. Follow Along: Making a Script Executable

Let's use the `hello.sh` script from the previous lesson.

First, navigate to the `Documents` directory:

```bash
cd ~/Documents
```

Check the current permissions:

```bash
ls -l hello.sh
```

Example output:

<img width="489" height="61" alt="ls -l hello" src="https://github.com/user-attachments/assets/b84368c6-ed20-46e5-bc01-697241ac8c55" />


Notice that none of the permission groups has execute permission (`x`).

### 4.1 Attempt to Execute the Script

Try running the script:

```bash
./hello.sh
```

You may receive an error similar to:

<img width="489" height="35" alt="hello sh" src="https://github.com/user-attachments/assets/b69c86fd-706b-455e-b23a-a7a25c395db4" />

Why does this happen?

The script does not currently have execute permission. Since the current account is `sysadmin`, and `sysadmin` owns the file, we need to add execute permission to the user (owner) category.

### 4.2 Add Execute Permission

Run:

```bash
chmod u+x hello.sh
```

Breaking down the command:

- `chmod` — Change permissions.
- `u` — Target the file owner.
- `+` — Add a permission.
- `x` — Add execute permission.
- `hello.sh` — The file being changed.

The command normally produces no output when successful.

### 4.3 Verify the New Permissions

Use `ls -l` again:

```bash
ls -l hello.sh
```

Compare the original permissions with the new permissions:

**Before:**

```text
-rw-r--r--
```

**After:**

```text
-rwxr--r--
```

The owner permission group has changed from:

```text
rw-
```

to:

```text
rwx
```

The owner now has read, write, and execute permissions.

The group and other permissions remain unchanged.

### 4.4 Execute the Script Again

Now try running the script:

```bash
./hello.sh
```

Output:

<img width="488" height="236" alt="Hello world" src="https://github.com/user-attachments/assets/3d63bb82-9841-40fe-9119-530fcd89abae" />

Success! The script can now be executed by the file owner.

## 5. Understanding `./` Before a Filename

You may have noticed that we used:

```bash
./hello.sh
```

instead of simply:

```bash
hello.sh
```

The `./` combination tells Linux to look for and run the file from the **current working directory**.

Here's what each character means:

| Symbol | Meaning |
|---|---|
| `.` | The current directory |
| `/` | Separates directory names from file names |

Therefore:

```bash
./hello.sh
```

means:

Run the file named `hello.sh` located in the current directory.

Linux normally searches directories listed in the `PATH` environment variable when you enter a command without a path. The current directory is not normally included in `PATH`, which is why `./` is used to run a file from the current directory.



