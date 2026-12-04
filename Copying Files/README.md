# Copying Files

The Linux `cp` command is used to create copies of files. Copying files is useful for several reasons:

- **Creating backups:** You can make a copy before editing a file so you can restore the original if something goes wrong.
- **Transferring files:** You can copy files to removable storage devices, such as USB drives.
- **Using templates:** You can copy an existing document and use the copy as a starting point for a new document.

## 1. The `cp` Command

The basic syntax is:

```bash
cp [OPTIONS] SOURCE DESTINATION
```

- `cp` — the command used to copy files.
- `OPTIONS` — optional settings that change how the command works.
- `SOURCE` — the file you want to copy.
- `DESTINATION` — where you want the copy to go.

The `cp` command requires at least two arguments: a source and a destination.

## 2. Copying a File to the Current Directory

Let's practise copying a file into your `Documents` directory.

First, move into the `Documents` directory:

```bash
cd ~/Documents
```

Remember:
- `cd` changes your current directory.
- `~` represents your home directory.
- `~/Documents` refers to the Documents directory inside your home directory.

Now, copy the `/etc/passwd` file into the current directory:

```bash
cp /etc/passwd .
```

The second argument is a single period (`.`). As you learned in the *Changing Directories* lesson, `.` is a shortcut that represents the current working directory.

Because you are currently inside `~/Documents`, the command creates a copy of `/etc/passwd` there.

You can confirm that the copy was created by listing the directory contents:

```bash
ls
```

You should see a file named `passwd`:

<img width="490" height="105" alt="password" src="https://github.com/user-attachments/assets/29cda625-f586-4e9d-99d0-4edcee64f424" />

The original file remains in `/etc/passwd`. The command creates another copy in your `Documents` directory; it does notl move or remove the original.

## 3. Understanding Permissions When Copying Files

Linux permissions affect whether you can copy a file.

To copy a file successfully, you generally need:

**For the source:**
- **Execute (`x`) permission** on the directory containing the file, so you can access the file through that directory.
- **Read (`r`) permission** on the file itself, so you can read its contents.

**For the destination:**
- **Write (`w`) permission** on the destination directory, so you can create the new file there.
- **Execute (`x`) permission** on the destination directory, so you can access it.

Your home directory and the `/tmp` directory are common locations where users typically have permission to create files.

Remember that permissions can vary depending on the system's configuration..


