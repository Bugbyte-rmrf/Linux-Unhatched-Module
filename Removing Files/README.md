# Removing Files

Linux provides the `rm` command to remove files and, with the appropriate options, directories.

One important thing to remember is that files deleted with `rm` do not normally go into a desktop Trash or Recycle Bin. They are generally deleted permanently.

The basic syntax is:

```bash
rm [OPTIONS] FILE
```

- `rm` — the command used to remove files.
- `OPTIONS` — optional settings that change how the command works.
- `FILE` — the file or directory you want to remove.

## 1. Removing a File

Without any options, the `rm` command is typically used to remove regular files.

Let's practise removing a file from the `Documents` directory.

First, switch to the directory:

```bash
cd ~/Documents
```

Now remove the file named `linux.txt`:

```bash
rm linux.txt
```

The command deletes the file.

You can confirm that it is gone by running:

```bash
ls linux.txt
```

<img width="491" height="62" alt="rm" src="https://github.com/user-attachments/assets/c7a77838-9594-4373-b95d-8f9f8ae66960" />

You should see an error similar to:

```text
ls: cannot access 'linux.txt': No such file or directory
```

This means the file is no longer available at that location.

## 2. Removing Directories

By default, `rm` does not remove directories.

For example, trying to remove the `Work` directory with:

```bash
rm Work
```

will produce an error similar to:

<img width="489" height="34" alt="rm work" src="https://github.com/user-attachments/assets/7e34f109-d041-4936-a98d-e7430888aa0d" />

To remove a directory and its contents, use the recursive option.

### The `-r` and `-R` Options

The `-r` and `-R` options tell `rm` to remove a directory recursively.

For example:

```bash
rm -r Work
```

This removes the `Work` directory along with its files and any subdirectories it contains.

You can confirm the directory has been removed by running:

```bash
ls Work
```

The command should report that the directory cannot be found.

<img width="489" height="48" alt="rm -r" src="https://github.com/user-attachments/assets/3f555384-2791-4eda-af27-fc77d42a50bf" />


**Important:** Recursive removal can delete a large number of files and directories. Always double-check the path before running `rm -r`.

## 3. Understanding Recursive Removal

The word **recursive** means that the command works through the directory and its contents, including subdirectories.

For example, imagine a directory structured like this:

```text
Work/
├── report.txt
├── notes.txt
└── Projects/
    ├── project1.txt
    └── project2.txt
```

Running:

```bash
rm -r Work
```

removes the entire `Work` directory, including:

- `report.txt`
- `notes.txt`
- The `Projects` subdirectory
- `project1.txt`
- `project2.txt`

The directory and everything inside it are removed.

## 4. Warning: Deletion Is Usually Permanent

The `rm` command does not normally send deleted files to a Trash or Recycle Bin.

For example:

```bash
rm linux.txt
```

deletes the file, and:

```bash
rm -r Work
```

deletes the directory and its contents.

These operations are generally permanent and may not be easily recoverable.

Before deleting files or directories:

- Check the filename or directory name carefully.
- Confirm that you are in the correct directory.
- Be especially cautious with recursive removal.
- Avoid running commands with paths you do not fully understand.

## 5. Removing Files and Permissions

Linux permissions affect whether you can delete files.

To delete a file from a directory, a user generally needs:

- **Write (`w`) permission** on the directory, to remove the directory entry.
- **Execute (`x`) permission** on the directory, to access and traverse it.

The file's own write permission is not normally required to delete it.

Regular users typically have these permissions in their home directories and their subdirectories.

Other security settings, such as a directory's sticky bit or access-control rules, can also affect deletion.
