# Text Editor: Introduction to `vi` and `vim`

## 1. What Is `vi`?

One of the most widely used text editors in Linux and UNIX systems is **`vi`**.

Linux has several text editors, ranging from lightweight editors such as `nano` to more feature-rich editors such as `emacs`. However, `vi` has some important advantages:

- **Widely available:** A version of `vi` is available on virtually every Linux distribution.
- **Terminal and graphical support:** It can be used from the command line and through graphical interfaces.
- **Long-standing commands:** Its core commands have remained consistent for decades. Skills learned on older versions are still useful with modern versions.

### `vi` versus `vim`

Many modern Linux systems do not include the original `vi`. Instead, they provide an improved version called **`vim`**, which stands for *Vi Improved*.

For the basic operations covered in this course, `vi` and `vim` work in much the same way.

**Pronunciation note:** `vi` is pronounced **"vee-eye"**. Although the letters stand for *visual*, the editor's name is traditionally spoken as the names of the two letters.

## 2. Opening a File with `vi`

To open an existing file or create a new one, type `vi` followed by the file's path:

```bash
vi newfile.txt
```

If `newfile.txt` already exists, the editor opens it. If it does not exist, `vi` prepares a new file with that name, which can be created when you save your work.

## 3. The Three Modes of `vi`

The `vi` editor uses three main modes:

1. **Command mode:** Used to move around the document, perform editing operations, and switch between modes.
2. **Insert mode:** Used to type and insert text into the document.
3. **Ex mode:** Used to enter commands for tasks such as saving and quitting.

When `vi` starts, it opens in **command mode**.

To return to command mode from another mode, press the **Esc** key.

This is important because many `vi` commands only work when the editor is in command mode.

## 4. Moving Around in Command Mode

In command mode, you can move the cursor around the document using keyboard commands.

Unlike a typical graphical text editor, `vi` was designed to work efficiently in a terminal without requiring a mouse.

Movement commands follow this general format:

```text
[count] motion
```

- `count` is an optional number indicating how many times to repeat the movement.
- `motion` is the key that specifies the direction or type of movement.

### Basic movement keys

| Key | Movement |
|---|---|
| `h` | Move one character left |
| `j` | Move one line down |
| `k` | Move one line up |
| `l` | Move one character right |
| `w` | Move forward one word |
| `b` | Move backward one word |
| `^` | Move to the first non-blank character of the line |
| `$` | Move to the end of the line |

**Arrow keys:** Modern versions of `vim` also support the arrow keys (`←`, `↓`, `↑`, `→`) for cursor movement.

### Using numbers with movement commands

You can place a number before a movement key to repeat that movement.

Examples:

```text
5h
```
Moves five characters to the left.

```text
3w
```
Moves forward three words.

The number tells `vi` how many times to perform the movement.

## 5. Moving to Specific Lines

You can also move directly to a particular line in a document.

| Command | Result |
|---|---|
| `5G` | Move to line 5 |
| `1G` | Move to the first line |
| `gg` | Move to the first line |
| `G` | Move to the last line |
| `Ctrl + G` | Display information about the current file and cursor position |

For example, entering:

```text
5G
```

moves the cursor to the fifth line of the document.

To check which line you are currently on, press **Ctrl + G** while in command mode.

# Text Editor: Command Mode Actions in `vi`

In a typical word processor, editing text involves familiar operations such as **cut, copy, and paste**.

The `vi` editor provides similar functionality, but it uses different commands. These commands are designed to work together with the cursor movement keys learned in the previous lesson.

## 1. Understanding the Main Actions

The three main editing actions in `vi` are:

| Standard operation | `vi` command | Meaning |
|---|---|---|
| Cut | `d` | Delete |
| Copy | `y` | Yank |
| Paste | `p` or `P` | Put |

In `vi`:

- **Delete (`d`)** removes text and places it in a buffer.
- **Yank (`y`)** copies text into a buffer without removing the original.
- **Put (`p` or `P`)** inserts the contents of the buffer elsewhere.

The buffer works similarly to a clipboard in a graphical text editor.

### Combining Actions with Movements

The editing commands can be combined with the movement commands from the previous lesson.

There are two general command formats:

```text
action [count] motion
```

or:

```text
[count] action motion
```

- `action` specifies what to do, such as delete or copy.
- `count` specifies how many times to repeat the movement.
- `motion` specifies which text the action should affect.

For example:

```text
d3w
```

Deletes three words, starting from the current cursor position.

```text
3dw
```

Also deletes three words.

Both formats can be used to combine an action with a movement.

## 2. Delete (`d`)

The `d` command deletes text from the document.

Deleted text is also placed in the buffer, meaning it can be put somewhere else using the `p` or `P` command.

Here are some common examples:

| Command | Result |
|---|---|
| `dd` | Delete the current line |
| `3dd` | Delete the current line and the next two lines |
| `dw` | Delete from the cursor to the end of the current word |
| `d3w` | Delete the next three words |
| `d4h` | Delete four characters to the left |

**Important:** The count determines how much text is affected. For example, `3dd` deletes three lines in total, starting with the current line.

## 3. Change (`c`)

The `c` command works similarly to delete, but with one important difference.

When you use `c`, `vi`:

1. Removes the selected text.
2. Places the removed text in the buffer.
3. Automatically switches to insert mode.

This allows you to immediately type replacement text.

Common examples:

| Command | Result |
|---|---|
| `cc` | Change the current line |
| `cw` | Change from the cursor to the end of the current word |
| `c3w` | Change the next three words |
| `c5h` | Change five characters to the left |

For example, if you use:

```text
cw
```

The current word is removed from the cursor position onward, and `vi` enters insert mode so you can type replacement text.

**Remember:** `d` deletes text and leaves you in command mode. `c` deletes text and switches you into insert mode.

## 4. Yank (`y`)

The `y` command copies text into the buffer without removing it from the document.

In `vi`, copying text is called **yanking**.

Common examples:

| Command | Result |
|---|---|
| `yy` | Yank (copy) the current line |
| `3yy` | Yank the current line and the next two lines |
| `yw` | Yank from the cursor to the end of the current word |
| `y$` | Yank from the cursor to the end of the line |

The original text remains unchanged after yanking.

You can then use `p` or `P` to put the copied text somewhere else.

## 5. Put (`p` and `P`)

The `p` and `P` commands insert text from the buffer into the document.

Unlike delete and yank, put does not use a movement command to select text. Instead, the two commands determine where the buffered text is inserted.

| Command | Result |
|---|---|
| `p` | Put text after the cursor |
| `P` | Put text before the cursor |

For example:

1. Use `yy` to copy the current line.
2. Move the cursor to another location.
3. Press `p` to insert the copied line after the cursor's line.

Use `P` instead if you want to insert the copied line before the cursor's line.

**Note:** When the buffer contains a complete line, `p` and `P` insert that line below or above the current line, respectively. For character-based text, they insert after or before the cursor position.

# Text Editor: Searching, Insert Mode, and Ex Mode in `vi`

In the previous lessons, we covered command mode, cursor movement, and editing actions such as deleting, changing, copying, and pasting text.

This lesson introduces three more important features of `vi`:

1. Searching for text.
2. Inserting text into a document.
3. Using Ex mode to manage files and save changes.

## 1. Searching in `vi`

Most word processors provide a Find function, commonly accessed using `Ctrl + F`.

In `vi`, this functionality is provided through **search commands**.

Searching is particularly powerful because it supports both ordinary text and regular expressions.

### Searching Forward

To search forward from the current cursor position:

1. Press `/` while in command mode.
2. Type the word or pattern you want to find.
3. Press `Enter`.

The cursor moves to the first matching result found after the current cursor position.

For example:

```text
/linux
```

Searches forward for the text `linux`.

### Moving Between Search Results

After performing a search, you can move between matching results using:

| Key | Purpose |
|---|---|
| `n` | Move to the next match in the current search direction |
| `N` | Move to the previous match in the opposite direction |

If the search reaches the end or beginning of the document, `vi` automatically wraps around and continues searching from the other side.

### Searching Backward

To search backward from the current cursor position:

1. Press `?` in command mode.
2. Type the search term or pattern.
3. Press `Enter`.

For example:

```text
?linux
```

Searches backward for `linux`.

**Remember:**

- `/pattern` searches forward.
- `?pattern` searches backward.
- `n` repeats the search in the current direction.
- `N` repeats it in the opposite direction.

## 2. Insert Mode

Insert mode is used to type and add text to a document.

You can enter insert mode from command mode in several ways. Each command determines where the cursor will be positioned when you begin typing.

### Common Insert Mode Commands

| Command | Purpose |
|---|---|
| `a` | Insert text immediately after the cursor |
| `A` | Insert text at the end of the current line |
| `i` | Insert text immediately before the cursor |
| `I` | Insert text at the beginning of the current line |
| `o` | Create a blank line below the current line and enter insert mode |
| `O` | Create a blank line above the current line and enter insert mode |

### Understanding the Difference

The commands may look similar, but their starting positions are different.

- `i` starts inserting before the cursor.
- `a` starts inserting after the cursor.
- `I` starts inserting at the beginning of the line.
- `A` starts inserting at the end of the line.
- `o` creates a new line below the current line.
- `O` creates a new line above the current line.

Once you have finished typing, press **Esc** to return to command mode.

## 3. Ex Mode

Ex mode is used to execute commands that manage the document and editor settings.

The name comes from the original `ex` editor, which preceded `vi`.

Originally, `ex` was a line-oriented editor. Its visual mode allowed users to view and edit multiple lines on the screen. This visual mode became so popular that it eventually developed into the `vi` editor.

Today, `vi` retains Ex commands, which are accessed by typing a colon (`:`) while in command mode.

These commands are commonly used to:

- Save files.
- Open other files.
- Navigate to specific lines.
- Quit the editor.
- Discard unsaved changes.

### Common Ex Mode Commands

| Command | Purpose |
|---|---|
| `:w` | Write (save) the current file |
| `:w filename` | Write the current contents to a file named `filename` |
| `:w!` | Force writing to the current file |
| `:1` | Move to line 1 |
| `:number` | Move to the specified line number |
| `:e filename` | Open the specified file |
| `:q` | Quit if there are no unsaved changes |
| `:q!` | Quit without saving changes |

### Saving a File

To save your current work, enter:

```text
:w
```

This writes the current contents to the file.

To save the current contents under another filename, use:

```text
:w newfile.txt
```

This writes a copy of the current contents to `newfile.txt`.

### Force Saving

You can use:

```text
:w!
```

This attempts to force the write operation, for example when the editor would otherwise refuse to overwrite a file.

However, it does not bypass every possible restriction, such as filesystem permissions.

### Opening Another File

To open another file from within `vi`, use:

```text
:e filename
```

For example:

```text
:e notes.txt
```

This opens `notes.txt` in the editor. If the current file has unsaved changes, `vi` may refuse to switch until those changes are saved or discarded.

### Quitting the Editor

To quit normally, use:

```text
:q
```

This works when there are no unsaved changes.

If you have made changes and try to quit without saving, `vi` will normally display a warning and refuse to exit.

To discard your changes and quit, use:

```text
:q!
```

The exclamation mark (`!`) tells `vi` to attempt to force the operation.

**Important:** Be careful with `:q!`. Any unsaved changes to the current file will be discarded.

## 4. Saving and Quitting with `ZZ`

There is another useful command available directly in command mode:

```text
ZZ
```

This is equivalent to:

```text
:wq
```

Both commands save the current file and then quit the editor.

Unlike `:wq`, `ZZ` does not require entering Ex mode first.

### Command Comparison

| Command | Result |
|---|---|
| `:w` | Save |
| `:q` | Quit if no unsaved changes |
| `:wq` | Save and quit |
| `ZZ` | Save and quit |
| `:q!` | Quit without saving |





