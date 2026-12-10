# Regular Expressions

A **regular expression**, often called a *regex*, is a pattern used to search for text.

Instead of searching for one exact word, regular expressions allow you to search for text that follows a particular pattern.

For example, you could search for:
- Lines that begin with a specific word.
- Lines that end with a particular character.
- Any single character in a specific position.
- One of several possible characters.
- Text containing repeated characters.

Regular expressions are commonly used with commands such as `grep`.

## 1. Basic and Extended Regular Expressions

Regular expressions have two common forms:

- **Basic Regular Expressions (BRE)**
- **Extended Regular Expressions (ERE)**

Most commands that support regular expressions can interpret basic regular expressions.

Extended regular expressions provide additional pattern-matching features. They are not supported by every command in the same way and often require a special option.

With `grep`, extended regular expressions can be enabled using the `-E` option.

For example:

```bash
grep 'pattern' file
```

Uses basic regular expressions by default.

```bash
grep -E 'pattern' file
```

Uses extended regular expressions.

## 2. Basic Regular Expression Characters

The following characters are commonly used in basic regular expressions.

| Character | Meaning |
|---|---|
| `.` | Matches any single character |
| `[ ]` | Matches any one character from the specified set |
| `[^ ]` | Matches any one character not in the specified set |
| `*` | Matches zero or more repetitions of the preceding character or expression |
| `^` | Matches the beginning of a line when placed at the start of a pattern |
| `$` | Matches the end of a line when placed at the end of a pattern |

Let's examine these in more detail.

### The `.` Character — Any Single Character

The period (`.`) matches any single character.

For example:

```bash
grep 'c.t' file
```

This pattern can match words such as:

```text
cat
cut
cot
```

The pattern means:
- `c` — the first character must be `c`.
- `.` — the next character can be anything.
- `t` — the final character must be `t`.

The pattern matches any three-character sequence that begins with `c` and ends with `t`.

### The `[ ]` Characters — A Specified Character Set

Square brackets allow you to specify a set of characters.

For example:

```bash
grep 'c[au]t' file
```

This matches:

```text
cat
cut
```

The pattern means:
- `c` — the first character is `c`.
- `[au]` — the next character must be either `a` or `u`.
- `t` — the final character is `t`.

Only one character from the bracketed set is matched.

### The `[^ ]` Characters — Characters Not in a Set

A caret (`^`) placed immediately after the opening square bracket means *not these characters*.

For example:

```bash
grep 'c[^au]t' file
```

This matches a three-character sequence beginning with `c` and ending with `t`, where the middle character is neither `a` nor `u`.

Possible matches include:

```text
cot
cat
```

Correction: `cat` is excluded by this pattern because its middle character is `a`. A valid example is:

```text
c9t
```

The important point is that the middle character must not be one of the characters listed inside the brackets.

### The `*` Character — Zero or More Repetitions

The asterisk (`*`) matches zero or more repetitions of the character or expression immediately before it.

For example:

```bash
grep 'ab*c' file
```

This can match:

```text
ac
abc
abbc
abbbc
```

The pattern means:
- `a` — the text starts with `a`.
- `b*` — zero or more `b` characters.
- `c` — the text ends with `c`.

Because `*` allows zero repetitions, `ac` also matches.

### The `^` Character — Beginning of a Line

When placed at the beginning of a regular expression, `^` matches the beginning of a line.

For example:

```bash
grep '^root' passwd
```

This searches for lines that begin with `root`.

A line containing `root` somewhere in the middle will not match this pattern.

### The `$` Character — End of a Line

When placed at the end of a regular expression, `$` matches the end of a line.

For example:

```bash
grep 'bash$' passwd
```

This searches for lines that end with `bash`.

A line containing `bash` followed by additional characters will not match this pattern.

## 3. Extended Regular Expression Characters

Extended regular expressions provide additional pattern-matching characters.

With `grep`, use the `-E` option to enable them.

```bash
grep -E 'pattern' file
```

The following characters are commonly used in extended regular expressions.

| Character | Meaning |
|---|---|
| `+` | One or more repetitions of the preceding character or expression |
| `?` | The preceding character or expression is optional |
| `{ }` | Specify a minimum, maximum, or exact number of repetitions |
| `|` | Alternation; matches one pattern or another |
| `( )` | Groups characters or expressions together |

### The `+` Character — One or More Repetitions

The plus sign (`+`) matches one or more repetitions of the preceding character or expression.

For example:

```bash
grep -E 'ab+c' file
```

This matches:

```text
abc
abbc
abbbc
```

But it does not match:

```text
ac
```

Unlike `*`, the `+` character requires at least one repetition.

### The `?` Character — Optional

The question mark (`?`) means the preceding character or expression is optional.

For example:

```bash
grep -E 'colou?r' file
```

This matches:

```text
color
colour
```

The `u` is optional, so the pattern matches both spellings.

### The `{ }` Characters — Specific Repetition Counts

Curly braces allow you to specify how many times the preceding character or expression should occur.

For example:

```bash
grep -E 'a{3}' file
```

This searches for exactly three consecutive `a` characters.

Other examples:

| Pattern | Meaning |
|---|---|
| `a{3}` | Exactly three `a` characters |
| `a{2,4}` | Between two and four `a` characters |
| `a{2,}` | At least two `a` characters |

### The `|` Character — Alternation

The vertical bar (`|`) means *or*.

For example:

```bash
grep -E 'cat|dog' file
```

This matches lines containing either:

```text
cat
dog
```

It can also match a line containing both words, since either pattern is present.

### The `( )` Characters — Grouping

Parentheses allow you to group parts of a pattern together.

For example:

```bash
grep -E 'ab(c|d)' file
```

This matches:

```text
abc
abd
```

The group `(c|d)` means either `c` or `d`.

Grouping becomes especially useful when combining repetition and alternation.
