# Moving Files

The Linux `mv` command is used to move files from one location in the filesystem to another.

Unlike the `cp` command, which creates a copy while leaving the original in place, `mv` moves the file to its new location.

The `mv` command can also be used to rename files.

## 1. The `mv` Command

The basic syntax is:

```bash
mv SOURCE DESTINATION
```

- `mv` — the command used to move or rename files.
- `SOURCE` — the file or path to the item being moved.
- `DESTINATION` — the location or new name for the item.

The `mv` command requires at least two arguments: a source and a destination.

## 2. Moving a File into Another Directory

Let's practise moving a file into another directory.

First, switch to the `Documents` directory:

```bash
cd ~/Documents
```

To move the file `people.csv` into the `Work` directory, execute:

```bash
mv people.csv Work
```

This command moves `people.csv` from the current directory into the `Work` directory.

If you move a file into another directory without specifying a new filename, it keeps its original name.

You can confirm that the file was moved by listing the contents of the `Work` directory:

```bash
ls Work
```

You should see:

<img width="490" height="63" alt="mv ls" src="https://github.com/user-attachments/assets/671e8ac8-a117-431f-83fb-9743a0f50a77" />

The file is no longer in the original `Documents` directory. It now resides inside `Work`.

## 3. Moving Multiple Files

The `mv` command can move multiple files in a single command.

When moving multiple files, the final argument must be the destination directory.

For example:

```bash
mv numbers.txt letters.txt alpha.txt School
```

This command moves the following files into the `School` directory:

- `numbers.txt`
- `letters.txt`
- `alpha.txt`

You can confirm the result by listing the contents of `School`:

```bash
ls School
```

The directory will contain:

<img width="490" height="47" alt=" mv files" src="https://github.com/user-attachments/assets/69a5a306-0a56-4d9e-bfd6-82fbed8938fb" />

The important thing to remember is that the destination directory must be the final argument in the command.

## 4. Renaming Files with `mv`

The `mv` command can also rename a file.

To rename a file, provide its current name as the source and the desired new name as the destination.

For example, to rename `animals.txt` to `zoo.txt`, use:

```bash
mv animals.txt zoo.txt
```

This changes the filename from `animals.txt` to `zoo.txt`.

You can confirm the change by listing the directory contents:

```bash
ls
```

You should now see:

<img width="490" height="160" alt="renaming" src="https://github.com/user-attachments/assets/a5569a21-79c4-4648-a6a0-50b32f569999" />

The original name `animals.txt` will no longer appear in that directory.

**Remember:** Renaming a file with `mv` does not create a second copy. It changes the file's name.

## 5. Moving Files and Permissions

Linux permissions can affect file management commands, including `mv`.

Moving a file generally requires:

- **Write (`w`) permission** on the source directory, so the file can be removed from that directory.
- **Execute (`x`) permission** on the source directory, so you can access it.
- **Write (`w`) permission** on the destination directory, so the file can be placed there.
- **Execute (`x`) permission** on the destination directory, so you can access it.

These permissions apply to the directories involved in the move.

In some cases, moving a file within the same filesystem is primarily a directory-entry operation, so the permissions on the file itself may not determine whether the move is allowed.

Other security controls, such as sticky bits or access-control rules, can also affect whether a move is permitted.
