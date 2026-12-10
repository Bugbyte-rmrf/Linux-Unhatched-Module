# Network Configuration

Network configuration involves understanding how a computer connects to a network and how to check whether communication with other computers is working.

Two useful commands for basic network configuration and troubleshooting are:

- `ifconfig` — Displays network interface configuration information.
- `ping` — Tests connectivity between computers on a network.

## 1. The `ifconfig` Command

The `ifconfig` command stands for **interface configuration**. It is used to display information about a computer's network interfaces.

The general syntax is:

```bash
ifconfig [OPTIONS]
```

A network interface is a connection through which a computer communicates over a network. For example, a computer might have a wired Ethernet interface and a wireless interface.

To display network interface information, run:

```bash
ifconfig
```

Example output:

<img width="481" height="263" alt="ifconfig" src="https://github.com/user-attachments/assets/9b334415-2ab1-4780-a360-abcf80da1323" />

You do not need to understand every field in this output yet. Focus on these important details:

### Understanding the Network Information

**1. Network interface name**

```text
eth0
```

This is the name of a network interface, commonly used for a wired Ethernet connection.

**2. IPv4 address**

```text
inet addr:192.168.1.2
```

The IPv4 address identifies the computer on the network. In this example, the address is `192.168.1.2`.

**3. Broadcast address**

```text
Bcast:192.168.1.255
```

The broadcast address is used to send network traffic to devices on the local network.

**4. Network mask**

```text
Mask:255.255.255.0
```

The network mask helps determine which IP addresses belong to the same network.

**5. Interface status**

```text
UP BROADCAST RUNNING MULTICAST
```

The `UP` and `RUNNING` indicators show that the interface is enabled and operational in this example.

### The Loopback Interface

You may also notice an interface named:

```text
lo
```

This is called the **loopback interface**.

It is a special network interface that allows a computer to communicate with itself using network protocols.

Its commonly used IPv4 address is:

```text
127.0.0.1
```

This address is also known as `localhost`.

For example, when an application communicates with `127.0.0.1`, it is communicating with the same computer rather than another machine on the network.

### Wireless Network Interfaces

The `iwconfig` command is similar to `ifconfig`, but it is specifically designed to display or configure wireless network interface information.

For example:

```bash
iwconfig
```

It can display information related to wireless connections, such as wireless mode and signal quality.

### Modifying Network Settings

The `ifconfig` command can also be used to temporarily modify network interface settings.

However, these changes are generally not persistent. They may be lost when the system restarts or when network configuration is reloaded.

For this reason, `ifconfig` is not usually the preferred method for making permanent network configuration changes.

**Modern Linux note:** `ifconfig` is considered an older networking command and may not be installed on newer Linux distributions. The modern `ip` command is commonly used instead.

For example:

```bash
ip address
```

This displays network interface addresses.

## 2. The `ping` Command

The `ping` command is used to test network connectivity between two computers.

It works by sending small network packets to another machine and waiting for a response.

If a response is received, it indicates that the destination is reachable through the network path being tested.

### Understanding Network Packets

Information sent across a network is divided into units of data called **packets**.

Packets contain information that allows them to travel across a network and reach their intended destination.

To communicate with another computer, the sender needs an address identifying that computer.

The `ping` command commonly uses an IP address to identify the destination.

### Basic `ping` Syntax

```bash
ping [OPTIONS] DESTINATION
```

The destination can be an IP address or a hostname.

For example:

```bash
ping 192.168.1.2
```

By default, `ping` continues sending packets until you stop it manually.

To stop the command, press:

**Ctrl + C**

### Limiting the Number of Ping Requests

You can use the `-c` option to specify how many packets should be sent.

For example:

```bash
ping -c 4 192.168.1.2
```

This sends four ping requests to the computer with the IP address `192.168.1.2`.

### Successful Ping Example

If the destination responds, you may see output similar to this:

<img width="487" height="148" alt="ping" src="https://github.com/user-attachments/assets/233e6d1e-ccc6-47a0-b1ea-f9e4bfe5dd69" />

The important part is:

```text
4 packets transmitted, 4 received, 0% packet loss
```

This tells us:

- Four packets were sent.
- Four responses were received.
- No packets were lost during this test.

This indicates successful communication with the destination.

### Unsuccessful Ping Example

If the destination cannot be reached, you may receive an error such as:

<img width="487" height="148" alt="ping3" src="https://github.com/user-attachments/assets/c29d093a-f539-4c12-b249-c46799954b5d" />

The message:

```text
Destination Host Unreachable
```

indicates that the system cannot find a working network path to the destination.

Possible causes include:

- The destination computer is switched off.
- The destination IP address is incorrect.
- There is a network connection problem.
- A router or other network device cannot reach the destination.

### Important: A Failed Ping Does Not Always Mean the Computer Is Offline

A computer may be reachable even if it does not respond to ping requests.

Some administrators configure computers or entire networks to block ping traffic for security reasons.

Therefore, a failed ping does not always prove that the destination is offline.

It only tells you that a response to the ping request was not received.

## 3. Using `ping` with Hostnames and Domain Names

You do not have to use an IP address with `ping`. You can also use a hostname or domain name.

For example:

```bash
ping -c 4 yahoo.com
```

When you use a domain name, the system must first translate that name into an IP address. This process is called **name resolution**, commonly performed through DNS.

If the ping succeeds, it demonstrates that:

1. The domain name was successfully resolved to an IP address.
2. The destination responded to the ping requests.

This is useful because it tests both name resolution and basic network connectivity.

However, a successful ping does not guarantee that every network service on the destination is working.

## 4. Leaving the Root Account

Once you have finished the exercises, use the `exit` command to leave the root account:

```bash
exit
```

Example:

<img width="488" height="47" alt="exitt" src="https://github.com/user-attachments/assets/285915f5-240c-4fe5-9171-f838c2d9f26c" />

You have now returned to your normal user account.

