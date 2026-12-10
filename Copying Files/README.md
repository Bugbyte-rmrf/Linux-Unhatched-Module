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

Remember that permissions can vary depending on the system's configuration.

# Copying Files: The `dd` Command

Linux provides another utility for copying data called `dd`.

While `cp` is commonly used to copy individual files and directories, `dd` can copy data at a low level, including raw data from entire disks and partitions.

The basic syntax is:

```bash
dd [OPTIONS] OPERAND
```

Unlike `cp`, the `dd` command uses special operands to tell it where to read data from, where to write it, and how much data to process.

## 1. What Is `dd` Used For?

The `dd` command has several useful applications:

- **Cloning disks and partitions:** Copying the contents of one storage device or partition to another.
- **Writing raw data:** Copying disk images or other raw data to removable devices, such as USB drives.
- **Backing up boot information:** It can be used to back up and restore the Master Boot Record (MBR) on systems that use that partitioning format.
- **Creating files of a specific size:** It can generate files filled with binary zeros, which can be useful when preparing a swap file.

Because `dd` works directly with storage devices, using the wrong input or output can cause serious data loss.

## 2. Creating a File with `dd`

Let's look at an example that creates a file containing 50 megabytes of zeros.

First, return to your home directory:

```bash
cd ~
```

Now execute:

```bash
dd if=/dev/zero of=/tmp/swapex bs=1M count=50
```
<img width="490" height="71" alt="dd if" src="https://github.com/user-attachments/assets/6d452a24-7fa2-4814-bb70-7e0504c7a496" />

This command creates a file named `swapex` inside the `/tmp` directory.

Let's break down how it works.

## 3. Understanding the `dd` Operands

The `dd` command uses several important operands.

### `if` — Input File

Specifies where `dd` reads data from.

```bash
if=/dev/zero
```

In this example, the input is `/dev/zero`.

`/dev/zero` is a special Linux device file that provides an unlimited stream of zero bytes.

### `of` — Output File

Specifies where `dd` writes the data.

```bash
of=/tmp/swapex
```

In this example, the output is a file named `swapex` inside `/tmp`.

### `bs` — Block Size

Specifies how much data `dd` reads and writes in each block.

```bash
bs=1M
```

The `1M` means each block is one mebibyte (1,048,576 bytes).

By default, block sizes are specified in bytes. Common suffixes include:

| Suffix | Meaning |
|---|---|
| `K` | Kilobytes |
| `M` | Megabytes |
| `G` | Gigabytes |
| `T` | Terabytes |

### `count` — Number of Blocks

Specifies how many blocks to process.

```bash
count=50
```

This tells `dd` to process 50 blocks.

## 4. Putting It All Together

Here is the complete command again:

```bash
dd if=/dev/zero of=/tmp/swapex bs=1M count=50
```

The command means:

1. Read data from `/dev/zero`.
2. Read and write data in blocks of 1 megabyte.
3. Process 50 blocks.
4. Write the resulting data to `/tmp/swapex`.

The total size is:

```text
1 MB × 50 = 50 MB
```

More precisely, the file contains 52,428,800 bytes, which is 50 MiB.

A successful command may display output similar to:

<img width="490" height="71" alt="dd if" src="https://github.com/user-attachments/assets/0645425f-b388-4e72-9c2e-430e6a885fce" />

The exact time and transfer speed will vary depending on the system.

## 5. Cloning Entire Disks

The `dd` command can also copy an entire storage device.

For example:

```bash
dd if=/dev/sda of=/dev/sdb
```

This command means:

- `if=/dev/sda` — Read data from the first disk.
- `of=/dev/sdb` — Write data to the second disk.

In other words, it copies the contents of `/dev/sda` directly to `/dev/sdb`.

When copying entire devices, you generally do not need to specify `bs` or `count`. Without these operands, `dd` continues reading until it reaches the end of the input.

**Important safety warning:** This example is for understanding the command, not something to run casually. The destination disk (`/dev/sdb`) will have its existing contents overwritten. Always verify the device names before using `dd` on real storage devices. Reversing the input and output could destroy the original data.



