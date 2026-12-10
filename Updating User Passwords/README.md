# Updating User Passwords

## The `passwd` Command

The `passwd` command is used to create or update a user's password in Linux.

Passwords help protect user accounts by ensuring that only authorized users can access them.

The general syntax is:

```bash
passwd [OPTIONS] [USER]
```

The command behaves differently depending on the privileges of the user executing it:

- **Regular users** can normally change only their own passwords.
- **Root users** can change the password of any user account.

## 1. Changing Your Own Password

When logged in as a regular user, you can change your password by executing:

```bash
passwd
```

For example, if you are logged in as `sysadmin`:

<img width="485" height="93" alt="passwd" src="https://github.com/user-attachments/assets/65d3da3b-e8b4-4dec-af94-26b70c0af312" />

The command prompts you to:

1. Enter your current password.
2. Enter your new password.
3. Enter your new password again to confirm it.

### Why Is Nothing Displayed When Typing a Password?

For security reasons, Linux does not display the characters you type when entering a password.

You will not see letters, numbers, or even asterisks (`*`) appearing on the screen.

This is normal behavior. Type the password and press Enter.

If the two new password entries do not match, the password change will not be completed.

## 2. Checking Password Status

Linux also allows users to view information about password settings.

To check the password status of an account, use the `-S` option:

```bash
passwd -S sysadmin
```

Example output:

<img width="488" height="33" alt="passwd sys" src="https://github.com/user-attachments/assets/b877420b-583f-4b6b-8761-8c59ab140701" />

This output contains several fields that describe the account's password status and expiration settings.

### Understanding the Output

| Field | Example | Meaning |
|---|---|---|
| User Name | `sysadmin` | The name of the user account. |
| Password Status | `P` | Indicates that the account has a usable password. |
| Last Change | `12/20/2017` | The date the password was last changed. |
| Minimum | `0` | Minimum number of days before the password can be changed again. |
| Maximum | `99999` | Maximum number of days a password can remain valid. |
| Warn | `7` | Number of days before expiration that the user is warned. |
| Inactive | `-1` | No inactivity period is configured after password expiration. |

### Understanding Password Status Codes

The password status field can contain different values:

| Status | Meaning |
|---|---|
| `P` | A usable password is set for the account. |
| `L` | The password is locked. |
| `NP` | No password is set. |

These values help administrators understand the password state of an account.

### Understanding Password Aging

Password aging refers to rules that control how long a password remains valid and when it can be changed.

For example, consider these values:

```text
0 99999 7 -1
```

They represent:

- **Minimum: `0`** — The password can be changed again immediately.
- **Maximum: `99999`** — The password is configured with a very long validity period.
- **Warning: `7`** — The user is warned seven days before the password expires.
- **Inactive: `-1`** — No inactive period is configured after password expiration.

These settings help administrators manage password expiration policies.

## 3. Changing Another User's Password

Regular users can normally change only their own passwords.

However, the root user has administrative privileges and can change passwords for other accounts.

### Switching to the Root Account

Use the following command:

```bash
su root
```

Enter the root password when prompted.

Your terminal prompt should change from:

```text
sysadmin@localhost:~$
```

to something similar to:

```text
root@localhost:~#
```

The `#` symbol indicates that you are operating as the root user.

### Changing Another User's Password

Once logged in as root, use the `passwd` command followed by the username.

For example, to change the password for `sysadmin`:

```bash
passwd sysadmin
```

Example:

<img width="488" height="92" alt="passwd sysadmin" src="https://github.com/user-attachments/assets/4adc0e65-3e9a-4d4a-a566-67b143d4f025" />

Notice that root is not prompted for the user's existing password.

This is because root has administrative privileges and can manage other users' passwords.

**Important:** When root changes another user's password, the new password takes effect immediately. The user will need to use the new password when logging in.

## 4. Leaving the Root Account

After completing the password management exercise, return to your normal user account using:

```bash
exit
```

Example:

<img width="488" height="47" alt="exitt" src="https://github.com/user-attachments/assets/cc3384cc-2eee-461f-bd7e-f019953b5053" />

You are now back in the `sysadmin` account.

---
