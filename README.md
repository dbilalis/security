# security

Coursework for **ΠΛΗ35** (Hellenic Open University) — *Εργασία 2*.

A collection of OS command-injection payloads used to practice and demonstrate
web application security concepts. Each file holds a single command wrapped in a
PHP `system()` call (embedded in a `<pre>` block) that would be submitted to a
vulnerable endpoint to probe a target host.

## Purpose

The files document, in a reproducible way, the steps of a command-injection
exercise — enumerating the filesystem, reading sensitive files, locating a flag,
and opening a reverse shell — against a lab/CTF machine.

## Contents

| Group | Files | What they do |
|-------|-------|--------------|
| Enumeration | `ls`, `list`, `list2`, `list_etc`, `list_home`, `list_usr`, `list_re`, `var`, `etc`, `html`, `find`, `find2`, `ree` | Walk the filesystem and web root, search for a `flag.*` file |
| Sensitive files | `passwd`, `shadow`, `group` | Read `/etc/passwd`, `/etc/shadow`, `/etc/group` |
| Tooling checks | `curl`, `nc`, `nc1`, `sql`, `mysql2`, `ping1` | Confirm available utilities and network reachability |
| Reverse shells | `open`, `open1`, `open_10_114`, `syz` | `openssl`-backed reverse shells to various lab IPs/ports |

## Usage

Each file's content is meant to be pasted into the injectable parameter of the
target web form. Example (`find`):

```php
system('find / -iname "flag.*"')
```

## ⚠️ Disclaimer

These payloads are for **educational use only**, against lab/CTF machines you own
or are explicitly authorised to test. Running them against systems without
permission is illegal.
