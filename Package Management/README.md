# Package Management

## What Is Package Management?

Package management is the process of installing, updating, searching for, and removing software on a computer.

In Linux, software is commonly distributed through **packages**. A package contains the files and information needed to install a particular application or software component.

Linux has several package management systems. Two of the most widely used are:

- **Debian-based systems** — Used by Debian, Ubuntu, and distributions derived from them.
- **Red Hat-based systems** — Used by Red Hat Enterprise Linux, Fedora, and related distributions.

The virtual machines used in this course run Ubuntu, which is based on Debian. Therefore, this lesson focuses on Debian's package management tools.

## Understanding `dpkg` and `apt-get`

At the lower level of Debian package management is the `dpkg` command.

`dpkg` handles the installation, removal, and management of individual Debian packages.

However, using `dpkg` directly can be challenging for beginners, especially when dealing with software dependencies.

This is where **APT (Advanced Package Tool)** comes in.

The `apt-get` command is a front-end tool that works with `dpkg` to make package management easier.

A front-end is a program that provides users with a more convenient way to interact with another program or system.

For this lesson, we'll primarily use `apt-get`.

## Administrative Access

Many package management operations modify system files and therefore require administrative privileges.

For this reason, the commands in this lesson will generally use `sudo`.

For example:

```bash
sudo apt-get update
```

When prompted, enter your user's password.

---

## 1. Installing Packages

Linux software is commonly distributed through online repositories.

A **repository** is a server or collection of servers that stores software packages and makes them available for installation.

Debian-based distributions maintain repositories containing thousands of software packages.

Before installing software, it is good practice to refresh the local list of available packages.

### Updating the Package List

Use:

```bash
sudo apt-get update
```

Example:

<img width="488" height="90" alt="sudo update" src="https://github.com/user-attachments/assets/c72b6368-8674-4ed7-b514-93f8897ad47c" />

This command downloads updated information about available packages from the configured repositories.

**Important distinction:** `apt-get update` refreshes the package information. It does not actually upgrade the installed software.

### Searching for Packages

Before installing software, you may want to find out whether a particular package is available.

Use the `apt-cache search` command:

```bash
apt-cache search [keyword]
```

The keyword is matched against package names and descriptions.

For example:

```bash
apt-cache search cow
```

Example output:

<img width="491" height="34" alt="apt cow" src="https://github.com/user-attachments/assets/eb10ac05-7447-4cea-945c-2d49714fa702" />

You can use multiple keywords to narrow your search.

For example:

```bash
apt-cache search web server
```

This searches package names and descriptions for the supplied terms. The results may include packages matching individual terms, so more specific searches can help narrow the results.

### Installing a Package

Once you have found the package you want, use:

```bash
sudo apt-get install [package]
```

For example, to install `cowsay`:

```bash
sudo apt-get install cowsay
```

Example output:

<img width="487" height="245" alt="sudo install" src="https://github.com/user-attachments/assets/100aba60-b336-42b8-8fc3-84ca7b760dc8" />

APT checks whether the required package and its dependencies are available, then installs them.

You may see a confirmation prompt asking whether you want to continue. Review the proposed changes before accepting.

### Trying the `cowsay` Program

The `cowsay` package installs a fun command that displays a speech bubble containing a message, with an ASCII-art cow underneath.

For example:

```bash
cowsay 'NDG Linux Unhatched'
```

Example output:

<img width="485" height="137" alt="cowsay" src="https://github.com/user-attachments/assets/eb66fc4a-24d1-499c-a71c-51871a58509a" />

The message is supplied as an argument to the command.

It is good practice to enclose phrases in single quotes when they contain spaces or characters that the shell might otherwise interpret specially.

---

## 2. Updating Packages

Installing a package is not the only way to use `apt-get`. It can also update software that is already installed.

If a package is already installed and a newer version is available, APT can upgrade it.

If the package is not installed, the `install` command can install it instead.

### Updating All Installed Packages

Updating the system's installed packages generally involves two steps.

**Step 1: Refresh the package lists**

```bash
sudo apt-get update
```

This retrieves the latest package information from the configured repositories.

**Step 2: Upgrade installed packages**

```bash
sudo apt-get upgrade
```

This checks for newer versions of installed packages and upgrades them where possible.

Example:

<img width="487" height="163" alt="update upgrade" src="https://github.com/user-attachments/assets/3103b9b7-d390-4765-b9d9-b6b2323fe5e0" />

In this example, no packages needed upgrading.

**Remember the difference:**

| Command | Purpose |
|---|---|
| `apt-get update` | Refreshes information about available packages. |
| `apt-get upgrade` | Upgrades installed packages when newer versions are available. |

Running `apt-get update` before `apt-get upgrade` helps ensure that APT is working with current package information.

---

## 3. Removing Packages

Sometimes you may want to uninstall software that is no longer needed.

APT provides two commonly used commands:

- `apt-get remove`
- `apt-get purge`

Both remove the installed package, but they handle its configuration files differently.

### Removing a Package

Use:

```bash
sudo apt-get remove [package]
```

For example:

```bash
sudo apt-get remove cowsay
```

This removes the package's installed program files but generally leaves its system-wide configuration files behind.

This can be useful if you might reinstall the software later and want to retain its configuration.

### Purging a Package

Use:

```bash
sudo apt-get purge [package]
```

For example:

```bash
sudo apt-get purge cowsay
```

This removes the package and its system-wide configuration files managed by the package manager.

Example output:

<img width="485" height="178" alt="sudo purge" src="https://github.com/user-attachments/assets/a1c0eab5-904e-4801-b261-6375c4434506" />

When prompted:

```text
Do you want to continue? [Y/n]
```

Enter `Y` to confirm the operation.

### Remove vs. Purge

| Command | What it does |
|---|---|
| `apt-get remove` | Removes the package but generally keeps its system-wide configuration files. |
| `apt-get purge` | Removes the package and its system-wide configuration files. |

**Important:** Purging does not necessarily delete every file associated with an application. For example, configuration or data stored in a user's home directory may remain.

---

## 4. Practical Exercises

Use your Ubuntu training virtual machine to practise the following commands.

1. Refresh the package information:

   ```bash
   sudo apt-get update
   ```

2. Search for packages related to cows:

   ```bash
   apt-cache search cow
   ```

3. Install the `cowsay` package:

   ```bash
   sudo apt-get install cowsay
   ```

4. Run the installed program:

   ```bash
   cowsay 'Learning Linux!'
   ```

5. Refresh the package information again:

   ```bash
   sudo apt-get update
   ```

6. Check for available package upgrades:

   ```bash
   sudo apt-get upgrade
   ```

7. Remove `cowsay` while retaining its system-wide configuration files:

   ```bash
   sudo apt-get remove cowsay
   ```

8. If you want to practise purging instead, reinstall the package and then run:

   ```bash
   sudo apt-get install cowsay
   sudo apt-get purge cowsay
   ```

*Note: Package availability, download sizes, and command output may differ depending on the Ubuntu version and configured repositories.*

---

## 5. Knowledge Check

1. What is package management?
2. What is a software repository?
3. What is the purpose of `dpkg`?
4. What does APT stand for?
5. Why is `apt-get` easier to use than managing packages directly with `dpkg`?
6. What does `sudo apt-get update` do?
7. Which command searches for available packages?
8. Which command installs a package?
9. What is the difference between `apt-get update` and `apt-get upgrade`?
10. What is the difference between `apt-get remove` and `apt-get purge`?
11. What does the `cowsay` package do?

## 6. Quick Reference

| Command | Purpose |
|---|---|
| `sudo apt-get update` | Refresh package information from repositories. |
| `apt-cache search cow` | Search for packages related to the keyword `cow`. |
| `sudo apt-get install cowsay` | Install the `cowsay` package. |
| `cowsay 'Hello World!'` | Run the installed `cowsay` program. |
| `sudo apt-get upgrade` | Upgrade installed packages. |
| `sudo apt-get remove cowsay` | Remove the package while generally retaining system-wide configuration files. |
| `sudo apt-get purge cowsay` | Remove the package and its system-wide configuration files. |


