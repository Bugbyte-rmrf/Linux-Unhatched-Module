# Viewing Files in Linux

## 1. Introduction to Viewing Files

Linux provides several commands that allow you to view the contents of files directly from the terminal.

In this lesson, we'll cover three commonly used commands:

- `cat` — Displays the entire contents of a file.
- `head` — Displays the beginning of a file.
- `tail` — Displays the end of a file.

Each command is useful in different situations, depending on how much of a file you want to see.

## 2. The `cat` Command

The `cat` command stands for **concatenate**.

It is commonly used to display the contents of small text files directly in the terminal.

The general syntax is:

```bash
cat [OPTIONS] [FILE]
```

Where:

- `cat` is the command.
- `[OPTIONS]` represents optional settings.
- `[FILE]` is the name or path of the file you want to view.

### 2.1 Follow Along: Viewing a Small File

First, navigate to the Documents directory:

```bash
cd ~/Documents
```

Now, display the contents of `animals.txt`:

```bash
cat animals.txt
```

Example output:

<img width="490" height="92" alt="cat animals" src="https://github.com/user-attachments/assets/e1c193d4-7c30-4f0f-916b-1087b8c80b1b" />

The `cat` command displays all five lines of the file.

### 2.2 When Should You Use `cat`?

The `cat` command displays the entire contents of a file at once.

This makes it useful for smaller files where the output is short enough to read comfortably.

However, when working with larger files, the output can become very long. It may scroll past the terminal screen, making it difficult to review.

Unlike pager commands, `cat` does not provide an interactive way to pause and scroll through its output.

For larger files, other commands may be more suitable.

## 3. Pager Commands: `more` and `less`

A pager is a command-line tool that allows you to view file contents one screen at a time.

Instead of displaying an entire large file at once, a pager lets you move through the output gradually.

Two common pager commands are:

- `more`
- `less`

These commands are useful when viewing large text files because they allow you to pause and navigate through the content.

We'll focus on `cat`, `head`, and `tail` in this lesson. 

## 4. The `head` and `tail` Commands

Sometimes you don't need to read an entire file. You may only want to preview a few lines to confirm that you're looking at the correct file.

This is where `head` and `tail` become useful.

- `head` displays lines from the beginning (top) of a file.
- `tail` displays lines from the end (bottom) of a file.

Their general syntax is:

```bash
head [OPTIONS] [FILE]
```

```bash
tail [OPTIONS] [FILE]
```

Both commands accept a filename as an argument.

### 4.1 Viewing the Entire File First

Let's use the `alpha.txt` file to compare the output of the three commands.

Display the entire file:

```bash
cat alpha.txt
```

Example output:

```text
A is for Apple
B is for Bear
C is for Cat
D is for Dog
E is for Elephant
F is for Flower
G is for Grapes
H is for Happy
I is for Ink
J is for Juice
K is for Kangaroo
L is for Lol
M is for Monkey
N is for Nickel
O is for Oval
P is for Pickle
Q is for Quark
R is for Rat
S is for Sloth
T is for Turnip
U is for Up
V is for Velvet
W is for Walrus
X is for Xenon
Y is for Yellow
Z is for Zebra
```

The file contains all 26 lines, from A to Z.

### 4.2 Using `head`

To display the beginning of the file, run:

```bash
head alpha.txt
```

Example output:

<img width="489" height="163" alt="Head alpha" src="https://github.com/user-attachments/assets/c03a9a27-5c9c-4768-8f30-14bcf313dae1" />

The `head` command displays the first ten lines by default.

### 4.3 Using `tail`

To display the end of the file, run:

```bash
tail alpha.txt
```

Example output:

<img width="489" height="163" alt="tail alpha" src="https://github.com/user-attachments/assets/1bbe9d5c-acd6-451c-85d1-866996b102a3" />

The `tail` command displays the last ten lines by default.

### 4.4 Understanding the Default Behavior

Both `head` and `tail` display ten lines by default.

| Command | What it displays |
|---|---|
| `cat alpha.txt` | All 26 lines |
| `head alpha.txt` | First 10 lines |
| `tail alpha.txt` | Last 10 lines |

Remember:

- `head` = beginning of the file.
- `tail` = end of the file.

## 5. Controlling the Number of Lines with `-n`

You don't always need exactly ten lines.

Both `head` and `tail` support the `-n` option, which allows you to specify how many lines you want to display.

The general syntax is:

```bash
head -n number_of_lines filename
```

```bash
tail -n number_of_lines filename
```

Replace `number_of_lines` with the number of lines you want to see.

### 5.1 Display the First Five Lines

To display only the first five lines of `alpha.txt`, run:

```bash
head -n 5 alpha.txt
```

Example output:

<img width="489" height="91" alt="head -n" src="https://github.com/user-attachments/assets/4105540b-e5ea-49b0-985f-db453fbaa5c7" />

Only the first five lines are displayed.

### 5.2 Display the Last Five Lines

To display only the last five lines of `alpha.txt`, run:

```bash
tail -n 5 alpha.txt
```

Example output:

<img width="489" height="91" alt="tail -n" src="https://github.com/user-attachments/assets/e77cc31c-60bd-44ce-9bb3-741d815c8ce3" />

Only the last five lines are displayed.

## 6. Why Are These Commands Useful?

Being able to view selected parts of a file is useful when working with different types of information.

For example:

**Using `cat`:**
- Quickly inspect a small text file.
- Display the complete contents of a file.

**Using `head`:**
- Preview the beginning of a file.
- Check the first few entries in a list.
- Inspect the beginning of a configuration file.

**Using `tail`:**
- Preview the most recent entries at the end of a file.
- Inspect the latest entries in a log file.
- Check the final lines of a document.

System log files are particularly useful examples because they are frequently updated with new entries. The `tail` command can help you inspect the most recent entries without displaying the entire log.



