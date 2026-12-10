# Filtering Input: The `grep` Command

The Linux `grep` command is a text filter used to search for a pattern in text.

It searches input and displays the lines that contain a match for the specified pattern.

This is especially useful when working with large text files. Instead of reading the entire file, you can use `grep` to display only the lines you are interested in.

## 1. The `grep` Command

The basic syntax is:

```bash
grep [OPTIONS] PATTERN [FILE]
```

- `grep` — the command used to search text.
- `OPTIONS` — optional settings that change how the search works.
- `PATTERN` — the text or search pattern you want to find.
- `FILE` — the file you want to search.

The pattern specifies what `grep` should look for, while the file specifies where it should look.

## 2. Searching a File for a Pattern

Let's practise searching a file in the `Documents` directory.

First, switch to the directory:

```bash
cd ~/Documents
```

If the `passwd` file is not already there, copy it from `/etc/passwd`:

```bash
cp /etc/passwd .
```

The `/etc/passwd` file contains entries for system accounts and user accounts. It can contain many lines, so searching it manually may be inconvenient.

We can use `grep` to find information about a particular user.

For example, search for the pattern `sysadmin` in the `passwd` file:

```bash
grep sysadmin passwd
```

The output may look like this:

<img width="491" height="32" alt="grep" src="https://github.com/user-attachments/assets/b68cf35b-7061-4206-9f4b-c9edd9eda31e" />

The command displays the line containing the pattern `sysadmin`.

Instead of printing the entire file, `grep` returns only the matching line or lines.

## 3. Understanding the Example

Let's break down the command:

```bash
grep sysadmin passwd
```

| Part | Meaning |
|---|---|
| `grep` | Search for a pattern |
| `sysadmin` | The pattern to search for |
| `passwd` | The file being searched |

The command searches the contents of `passwd` for lines containing `sysadmin`.

The pattern can appear anywhere in a line. A match does not necessarily mean the entire line is exactly equal to the pattern.

In this example, `sysadmin` appears several times in the matching line, including as the username and in the home directory path.

## 4. Why Use `grep`?

Imagine a file containing hundreds or thousands of lines.

If you want to find a particular word or piece of information, reading every line manually can take a long time.

Using `grep` allows you to search for a pattern and display only the relevant lines.

For example:

```bash
grep bash passwd
```

This searches the `passwd` file for lines containing `bash`.

Or:

```bash
grep root passwd
```

This searches for lines containing `root`.

The pattern can be a simple word or a more complex search expression. `grep` supports more advanced pattern matching, including regular expressions.
