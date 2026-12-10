
# Eagle

Simplistic TCP scanner for home networks.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Scope and Limitations](#scope-and-limitations)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
- [Options](#options)
- [Examples](#examples)
- [Output Format](#output-format)
- [How It Works](#how-it-works)
- [Legal and Ethical Use](#legal-and-ethical-use)

## Overview

Eagle is a simple TCP port scanner with a built-in local network discovery tool. Results are displayed on screen and can be saved as a Markdown file.

It is designed for anyone who wants to document a scan of their home network without having to combine several tools or commands. Run without arguments, Eagle discovers the hosts on your local subnet, lets you choose which to scan, and reports their open ports.

Ports can also be scanned on remote servers, provided the address is supplied with the `-a` option and you are authorised to scan it (see [Options](#options)).

## Features

- Network scanner used by default to identify live hosts on the local subnet
- Interactive target selection: pick individual hosts or scan all of them
- Ports 1–65535 scanned on each host by default, or any ports you specify
- Provides 100 threads per host.
- Addresses and ports can be supplied on the command line or read from files
- Open ports are formatted and, optionally, saved to a **.md** file once the scan completes

## Scope and Limitations

**In scope:**

- IPv4 host discovery on the local network
- TCP connect scanning of selected hosts and ports
- Reporting open ports on screen and in a Markdown file

**Out of scope:**

- UDP scanning
- IPv6
- Service or version detection and OS fingerprinting
- Vulnerability assessment
- Host discovery using a VPN

**Known limitations:**

- Host discovery assumes a `/24` subnet derived from the host's own address (for example `192.168.1.0/24`)
- Discovery uses ARP, so it only finds hosts on the same layer 2 network
- Eagle uses full TCP connections (`connect`), not SYN scanning; it is reliable but easily logged by the target
- The default scan covers ports 1–65535. There is no range syntax, so to scan other ports list them with `-p` or `-pF`
- `-t` limits the time spent on each host. If the limit is reached, results for that host may be incomplete
- Each connection attempt uses a fixed timeout of roughly one second
- Address and port files are read relative to the current working directory
- Ports and addresses are not validated before scanning

## Requirements

- Python 3.12 or later
- [Scapy](https://scapy.net/) (used for ARP host discovery)
- Linux or macOS. Root privileges are required (raw sockets are used for discovery). **Windows is not supported**

## Installation

```bash
git clone <repository-url>
cd eagle
python3 -m venv .venv
.venv/bin/pip install scapy
```

**or (Recommended):**

```
pipx install git+https://github.com/samuelkerr40/eagle.git
```
## Usage

Eagle must be run as root. When using a virtual environment, call its interpreter directly so that `sudo` can find Scapy:

```bash
sudo .venv/bin/python . [OPTIONS]
```

**If installed using pipx:**

```
sudo eagle [OPTIONS]
```

Run from the project root. With no options, Eagle scans the local network for hosts and prompts you to choose targets.

## Options

| Flag                    | Description                                                                   | Default                        | Required |
| ----------------------- | ----------------------------------------------------------------------------- | ------------------------------ | -------- |
| `-a`, `--address`       | One or more IPv4 addresses to scan (space separated). Skips network discovery | Network discovery              | No       |
| `-p`, `--ports`         | One or more ports to scan (space separated)                                   | 1–1024                         | No       |
| `-t`, `--timeout`       | Maximum time in seconds to spend scanning each host                           | None (scan runs to completion) | No       |
| `-aF`, `--address-file` | Read addresses from a file (can be presented any way)                         | None                           | No       |
| `-pF`, `--ports-file`   | Read ports from a file (can be presented any way)                             | None                           | No       |
| `-h`, `--help`          | Show help and exit                                                            | n/a                            | No       |

**Notes on files:** Any IPv4 address (or, for ports files, any number of up to five digits) found in the file is used, so one entry per line is recommended. If both a file and the equivalent inline option are given, the file takes precedence.

## Examples

**Discover and scan hosts on the local network**

```bash
sudo .venv/bin/python .
```

Eagle lists the hosts found on the subnet and prompts for a selection (for example `0 2`, or `a` for all). The selected hosts are scanned on ports 1–1024.

**Scan specific ports on a single host**

```bash
sudo .venv/bin/python . -a 192.168.1.10 -p 22 80 443
```

Network discovery is skipped. Only the three listed ports are checked.

**Scan multiple hosts from a file**

```bash
sudo .venv/bin/python . -aF targets.txt
```

`targets.txt` contains one address per line:

```
192.168.1.10
192.168.1.22
```

**Scan all ports**

```bash
seq 1 1024 > convports.txt
sudo .venv/bin/python . -a 192.168.1.10 -pF convports.txt
```

**Limit the time spent on each host**

```bash
sudo .venv/bin/python . -a 192.168.1.10 -t 30
```

## Output Format

**On screen**, each host is shown under a banner followed by its open ports. Hosts with no open ports are marked `None`:

```
---------------192.168.1.1---------------
--> ACTIVE: 53
--> ACTIVE: 80
---------------192.168.1.23---------------
None
```

Scapy also prints its own progress messages during host discovery.

After the results are displayed, Eagle asks whether to save them. The file is written to the current working directory and named with the current date and time (for example `2026-12-05 14:30:12.123456.md`).

**In the file**, results are formatted as Markdown. Hosts with no open ports appear as a heading only:

```markdown
# Eagle Scan: 2026-12-05 14:30:12.123456

---
## 192.168.1.1:
---
> ACTIVE: 53
> ACTIVE: 80

---
## 192.168.1.23:
---
```

## How It Works

1. **Argument handling** (`__main__.py`): checks for root privileges, parses the command-line options and reads any address or ports files. Numbers and IPv4 addresses are extracted with a regular expression.
2. **Target selection** (`netscan.py`): if no addresses were given, Eagle determines the host's local IP by opening a UDP socket (no traffic is sent) and derives a `/24` range from it. Scapy then broadcasts an ARP request across the range with a three-second timeout. Responding hosts are listed and the user chooses which to scan. If none respond, addresses can be entered manually.
3. **Port scanning** (`portscan.py`): for each host, the target ports are placed in a queue and consumed by 100 worker threads. Each worker attempts a TCP connection using `connect_ex`; a return value of `0` means the port is open. Without `-t`, Eagle waits for all workers to finish. With `-t`, it moves on once the time limit is reached.
4. **Reporting** (`scanmanager.py`): collects the results, prints them and, if requested, writes them to a Markdown file.

```mermaid
flowchart TD
    A[Start: sudo python .] --> B{Root privileges?}
    B -- No --> X[Exit with error]
    B -- Yes --> C[Parse options and read files]
    C --> D{Addresses supplied?}
    D -- No --> E[Derive /24 subnet and send ARP requests]
    E --> F{Hosts found?}
    F -- Yes --> G[User selects targets]
    F -- No --> H[User enters targets manually]
    D -- Yes --> I[Build target list]
    G --> I
    H --> I
    I --> J[For each host: queue ports]
    J --> K[100 worker threads attempt TCP connections]
    K --> L[Collect open ports]
    L --> M[Display results]
    M --> N{Save to file?}
    N -- Yes --> O[Write Markdown file]
    N -- No --> P[End]
    O --> P
```

## Legal and Ethical Use

Eagle is provided for educational purposes and for auditing networks that you own or have explicit written permission to test. Scanning systems without authorisation may be illegal in your country and may breach the terms of your internet service provider or hosting provider.

The author accepts no liability for misuse of this software or for any damage arising from its use. You are solely responsible for ensuring that your use of Eagle is lawful.
