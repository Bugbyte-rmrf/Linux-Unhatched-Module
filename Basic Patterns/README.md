# Basic Patterns

Regular expressions are patterns that certain Linux commands can interpret to search and match text.

In the previous lesson, we introduced the basic and extended regular expression characters. In this lesson, we'll explore how to use those characters with the `grep` command.

The examples use `grep` to search files and display matching text. In some terminal environments, matching text is highlighted in red to make the results easier to identify.

## 1. Searching for Literal Text

The simplest regular expression uses literal characters.

For example, to search for the word `sysadmin` in the `passwd` file:

```bash
grep sysadmin passwd
```

This searches the file for lines containing `sysadmin`.

The output may look like this:

<img width="491" height="32" alt="grep sys" src="https://github.com/user-attachments/assets/b64febd9-2582-40d5-b148-2e29a400cc51" />

This is a basic search because it looks for the exact sequence of characters `sysadmin`.

## 2. Anchor Characters

Anchor characters help narrow down search results by specifying where a pattern must appear in a line.

The two important anchor characters are:

- `^` — Matches the beginning of a line.
- `$` — Matches the end of a line.

### The `^` Character — Beginning of a Line

The caret (`^`) ensures that a pattern appears at the beginning of a line.

For example:

```bash
grep '^root' /etc/passwd
```

This searches `/etc/passwd` for lines that begin with `root`.

A matching line might look like:

<img width="490" height="73" alt="grep roott" src="https://github.com/user-attachments/assets/d5c51e16-e22d-4daa-b5d1-aea5d50f9328" />

Notice that `^` is placed before `root`.

Without the anchor, `grep root` would also find lines where `root` appears somewhere in the middle.

### The `$` Character — End of a Line

The dollar sign (`$`) ensures that a pattern appears at the end of a line.

First, examine the contents of `alpha-first.txt`:

```bash
cat alpha-first.txt
```

Example contents:

<img width="490" height="102" alt="cat alpha" src="https://github.com/user-attachments/assets/f48912fe-dc80-408f-874e-b6e1f2aa842e" />

To find lines that end with the letter `r`, use:

```bash
grep 'r$' alpha-first.txt
```

The result:

<img width="490" height="50" alt="grep alpha" src="https://github.com/user-attachments/assets/9e988ea7-c29d-4980-9326-f99f573a8ea3" />

The `$` character is placed after `r` because we want `r` to be the final character in each matching line.

**Remember:** The position of anchor characters matters. `^` should be at the beginning of the pattern to anchor the search to the start of a line, while `$` should be at the end to anchor it to the end.

### Why Use Single Quotes?

You will notice that many of the examples place regular expressions inside single quotes:

```bash
grep '^root' /etc/passwd
```

Single quotes protect the pattern from being interpreted or modified by the shell before it reaches `grep`.

This is especially useful when working with special characters such as `$`.

## 3. Matching a Single Character with `.`

The period (`.`) matches any one character except a newline.

For example, examine the `red.txt` file:

```bash
cat red.txt
```

Example contents:

<img width="499" height="175" alt="cat red" src="https://github.com/user-attachments/assets/6b003ad3-b551-4b91-a005-c946cb1310f4" />

To find lines containing `r`, followed by any two characters, followed by `f`, use:

```bash
grep 'r..f' red.txt
```

The result:

<img width="490" height="47" alt="grep r f" src="https://github.com/user-attachments/assets/de20a708-3d4b-49bf-9964-6cb16ec77092" />

The pattern works as follows:

- `r` — The first character must be `r`.
- `.` — The next character can be anything.
- `.` — The following character can also be anything.
- `f` — The final character in the matched sequence must be `f`.

You can use the period multiple times.

For example, to find four-character sequences that begin with `r` and end with `d`:

```bash
grep 'r..d' red.txt
```

The result:

<img width="490" height="47" alt="grep r d" src="https://github.com/user-attachments/assets/6a8cf96d-96ab-4b0c-8eb9-f6e3e736c27b" />

### Matching Four or More Characters

You can also use four periods:

```bash
grep '....' red.txt
```

This searches for lines containing at least four consecutive characters.

The result includes:

<img width="490" height="116" alt="grep red txt" src="https://github.com/user-attachments/assets/8ecba3af-4a44-4fab-b10f-89dd41e8591b" />

Notice that the line does not need to contain exactly four characters. It only needs to contain a sequence of four consecutive characters.

## 4. Matching a Single Character with `[ ]`

Square brackets allow you to specify which characters can match a particular position.

For example, consider a file named `profile.txt`:

```bash
cat profile.txt
```

Example contents:

<img width="486" height="110" alt="cat profile" src="https://github.com/user-attachments/assets/dd167dc0-74f3-48ba-bee7-9fedf3c27b6d" />

To find all lines containing at least one number, use:

```bash
grep '[0123456789]' profile.txt
```

You can also use a character range:

```bash
grep '[0-9]' profile.txt
```

Both patterns match any line containing at least one digit from `0` to `9`.

The matching lines are:

<img width="489" height="75" alt="grep 0-9" src="https://github.com/user-attachments/assets/c0085821-f57d-4a17-9981-71573b6ba3df" />

### Matching Characters Outside a Set with `[^ ]`

You can use a caret (`^`) immediately after the opening square bracket to negate the character set.

For example:

```bash
grep '[^0-9]' profile.txt
```

This matches lines containing at least one character that is not a digit.

The matching lines are:

<img width="489" height="75" alt="grep 09" src="https://github.com/user-attachments/assets/3e1dc0ca-4c5b-4bc0-8c9c-13ddf096f656" />

**Important distinction:** `[^0-9]` does not mean "find lines that contain no numbers."

It means "find lines that contain at least one non-numeric character."

That is why `I am 37 years old.` matches: although it contains numbers, it also contains letters, spaces, and punctuation.

The lines containing only numbers do not match.

### Matching Special Characters Literally

Characters that normally have a special meaning in regular expressions can behave as ordinary characters when placed inside square brackets.

For example, the period (`.`) normally matches any single character.

However:

```bash
grep '[.]' profile.txt
```

searches specifically for lines containing an actual period.

The matching lines are:

<img width="489" height="75" alt="grep prof" src="https://github.com/user-attachments/assets/ddaa3450-1cd1-4fa1-84aa-afc59753dcef" />

The period inside `[.]` is treated literally rather than as a wildcard.

## 5. Matching Repeated Characters with `*`

The asterisk (`*`) matches zero or more occurrences of the character or expression immediately before it.

Let's use the `red.txt` file again:

```bash
cat red.txt
```

To find lines containing `r`, followed by zero or more `e` characters, followed by `d`, use:

```bash
grep 're*d' red.txt
```

The matching lines include:

<img width="489" height="75" alt="grep red red" src="https://github.com/user-attachments/assets/9607339d-9c39-416a-80de-5dde6e4bd415" />

Why do these match?

- `r` — Must appear first.
- `e*` — Zero or more `e` characters can follow.
- `d` — Must appear after the `e` characters.

Because `*` allows zero occurrences, `rd` also matches.

### Combining `*` with Square Brackets

You can also use square brackets before an asterisk.

For example:

```bash
grep 'r[oe]*d' red.txt
```

This matches lines containing `r`, followed by zero or more occurrences of either `o` or `e`, followed by `d`.

Matching lines include:

<img width="487" height="90" alt="grep roed" src="https://github.com/user-attachments/assets/aceb4c0d-e7d8-4620-8b9a-954c31a7fc12" />

The `[oe]` character set allows either `o` or `e` to appear, while `*` allows those characters to repeat or not appear at all.

### Why `*` Can Sometimes Match Everything

Consider these patterns:

```bash
grep '.*' red.txt
grep 'e*' red.txt
grep 'z*' red.txt
```

You may notice that all three can match every line in the file.


<img width="488" height="177" alt="grep e" src="https://github.com/user-attachments/assets/41d619bf-90d3-4ef6-87e9-046febc7f4cb" />

Why?

Because `*` allows zero occurrences of the preceding character or expression.

For example, `z*` can match a position where there are zero `z` characters. Every line contains such a position.

<img width="488" height="177" alt="grep z" src="https://github.com/user-attachments/assets/b06aaf1b-937d-4009-ac70-d9916149c699" />

The pattern `.*` is even broader because the period can match any character, and the asterisk allows zero or more of them.

### Making `*` More Useful

To make the asterisk more specific, combine it with another character.

For example:

```bash
grep 'ee*' red.txt
```

This searches for one `e` followed by zero or more additional `e` characters.

In other words, it matches lines containing at least one `e`.

Matching lines include:

<img width="484" height="107" alt="grep ee" src="https://github.com/user-attachments/assets/d5ce63ef-342f-46a5-bf87-d36bfe9ad30b" />

The first `e` is required. The second `e` followed by `*` is optional and can repeat.

## 6. Using Standard Input with `grep`

So far, our examples have provided a filename to `grep`.

However, `grep` can also read input directly from **standard input (stdin)** when no filename is supplied.

Standard input is the stream from which a command receives information. It normally comes from the keyboard, although it can also come from another command.

For example, run:

```bash
grep 'hello'
```

The terminal will wait for you to enter text.

Type:

```text
hello world
good morning
hello Linux
```

`grep` will display the lines containing `hello` as you enter them.

To finish entering input and return to the shell prompt, press:

**Ctrl + D**

This sends an end-of-file signal to `grep`.

### Why Is Standard Input Useful?

Standard input allows commands to receive information without needing a file.

It also makes it possible to connect commands together using pipes. For example:

```bash
cat passwd | grep sysadmin
```

Here:

- `cat passwd` displays the contents of the file.
- `|` sends that output to the next command.
- `grep sysadmin` filters the incoming text and displays matching lines.

This is a simple example of combining Linux commands.

## 7. Returning to the Home Directory

When you have finished the exercises, return to your home directory:

```bash
cd ~
```

Remember that `~` represents your home directory.
