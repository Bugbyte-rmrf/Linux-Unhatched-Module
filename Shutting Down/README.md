# Shutting Down the System

## The `shutdown` Command

The `shutdown` command safely schedules a system shutdown.

When a shutdown is scheduled:

- All logged-in users are notified that the system is going down.
- During the final five minutes before shutdown, new users are prevented from logging in.
- The system shuts down at the scheduled time.

The general syntax is:

```bash
shutdown [OPTIONS] TIME [MESSAGE]
```

- **OPTIONS** — Optional settings that control the shutdown.
- **TIME** — Required. Specifies when the shutdown should begin.
- **MESSAGE** — Optional. A message sent to users who are logged in.

## Running `shutdown` with Administrative Access

The `shutdown` command requires administrative privileges. For this lesson, switch to the `root` account:

```bash
su -
```

Enter the password when prompted.

Your prompt should change from something like:

```text
sysadmin@localhost:~$
```

to:

```text
root@localhost:~#
```

The `#` prompt indicates that you are operating as the root user.

## Shutting Down Immediately

To schedule a shutdown immediately, use:

```bash
shutdown now
```

Example:

<img width="488" height="131" alt="shutdown" src="https://github.com/user-attachments/assets/9a43c659-6ec8-4731-b5be-572f7ed15603" />

The system broadcasts a notification to logged-in users.

**Important:** The course virtual machines are configured so that they will not actually shut down. You can run the command to observe its behavior, but the machine will return to the terminal prompt after the countdown instead of powering off. You may need to press `Enter` or `Ctrl+C` to return to the command prompt.

## Understanding the TIME Argument

Unlike some other commands used to shut down a system, `shutdown` requires a time argument.

There are three common ways to specify when the shutdown should begin:

| TIME format | Meaning | Example |
|---|---|---|
| `now` | Shut down immediately | `shutdown now` |
| `hh:mm` | Shut down at a specific time | `shutdown 01:51` |
| `+minutes` | Shut down after a number of minutes | `shutdown +5` |

### 1. Using `now`

```bash
shutdown now
```

This schedules an immediate shutdown.

### 2. Using a Specific Time

```bash
shutdown 01:51
```

This schedules the shutdown for 1:51 according to the system's clock.

<img width="488" height="91" alt="shutdown 0151" src="https://github.com/user-attachments/assets/c58fa979-b046-43a5-90d3-0f291c3c8d7f" />

### 3. Using a Delay

```bash
shutdown +5
```

This schedules the shutdown to begin five minutes later.

A delay is useful when users need time to save their work and log out.

## Checking the System Time

When scheduling a shutdown using a specific time, remember that the system clock may use a different timezone from your local timezone.

You can check the system's current date and time with:

```bash
date
```

Example output:

<img width="488" height="33" alt="date" src="https://github.com/user-attachments/assets/64382b63-6513-47c7-8276-44d995c5d5c6" />

The output contains:

- **Sat** — Day of the week
- **Oct** — Month
- **3** — Day of the month
- **22:15:58** — Time
- **UTC** — Timezone
- **2020** — Year

UTC stands for **Coordinated Universal Time**. It is a standard time reference used around the world.

Always check the system clock before scheduling a shutdown for a specific time, especially if the machine uses UTC or another timezone.

## Adding a Shutdown Message

The optional `MESSAGE` argument allows you to send a custom notification to users who are currently logged in.

For example:

```bash
shutdown +1 "Goodbye World!"
```

This schedules a shutdown one minute from now and broadcasts a message. When the scheduled time arrives, users receive another notification.

<img width="482" height="206" alt="shutdown goodbye" src="https://github.com/user-attachments/assets/4b559ffe-0346-45ec-bbd3-7dfb0d45429c" />

The message is useful when administrators need to explain why the system is going down or give users additional instructions.


