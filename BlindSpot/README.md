# BlindSpot — Walkthrough

A step-by-step writeup documenting the compromise of the **BlindSpot** machine, from initial reconnaissance to full root access.

---

## 1. Reconnaissance

### Port scan

A full TCP port scan was run against the target to identify open services:

```bash
nmap -p- -Pn --min-rate 5000 192.168.1.61
```

Only two ports were found open: **22/tcp (SSH)** and **80/tcp (HTTP)**.

![Nmap scan results](Images/01-nmap-scan.png)

### Directory enumeration

With a web service exposed on port 80, a directory brute-force was performed using Gobuster and a medium-sized wordlist:

```bash
gobuster dir -u http://192.168.1.61/ -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
```

The scan completed without turning up any additional directories or files of interest.

![Gobuster directory scan](Images/02-gobuster-scan.png)

---

## 2. Initial Access

Since directory enumeration yielded no results, the web page itself was inspected directly. The front page simply displayed the message **"Flag is not here"**, which turned out to be a hint rather than a dead end.

![Front page message](Images/03-flag-not-here.png)

Following that hint, the raw HTTP response was retrieved with `curl -s`, revealing a block of invisible/steganographic characters hidden in the page source:

```bash
curl -s http://192.168.1.61/
```

![Hidden characters in the HTTP response](Images/04-curl-steganography.png)

Decoding this content with an online steganography decoder returned a set of credentials:

```
flag{1nv151b13:invisible}
```

This flag effectively doubles as a username/password pair (`1nv151b13` / `invisible`), which was used to authenticate over SSH:

![SSH login as 1nv151b13](Images/05-ssh-login.png)

---

## 3. Privilege Escalation

### Collecting the user flag

Once inside as the `1nv151b13` user, the first flag was retrieved and `sudo` privileges were checked:

```bash
cat user.txt
sudo -l
```

The user had no `sudo` rights on the machine, so a different escalation path was required.

![User flag and failed sudo check](Images/06-user-flag-sudo.png)

### Locating a SUID binary

A search for SUID binaries on the filesystem was run next:

```bash
find / -perm -4000 2>/dev/null
```

Among the results, `/usr/bin/` itself stood out as executable with SUID permissions — an unusual and exploitable misconfiguration.

![SUID search results highlighting /usr/bin/](Images/07-suid-find.png)

### Exploiting the SUID misconfiguration

On this particular distribution (Alpine-based), the SUID bit set on `/usr/bin/` allows the `ed` text editor to be invoked with elevated privileges. This can be abused to edit `/etc/passwd` directly and change the UID of the current user to `0`, effectively promoting it to `root`:

```bash
printf 'e /etc/passwd\ns,1nv151b13:x:1000:1000,1nv151b13:x:0:0,\nw\nq\n' | '/usr/bin/ '
```

After modifying `/etc/passwd`, re-authenticating over SSH grants a shell with UID `0`, giving full access to `/root` and the final flag:

![Root shell and root flag](Images/08-root-privesc.png)

```
flag{root-8083a5afb210d1ec3384979780320c1b}
```

---

## Summary

| Stage | Technique |
|---|---|
| Reconnaissance | `nmap` full port scan |
| Enumeration | `gobuster` directory brute-force (no results) |
| Initial foothold | Hidden/steganographic text in the HTTP response, decoded to SSH credentials |
| Privilege escalation | SUID misconfiguration on `/usr/bin/` abused via `ed` to rewrite `/etc/passwd` and escalate UID to `0` |

**Flags captured:**
- User: `flag{user-1f1ae47bd96611161d31fc093e6100ac}`
- Root: `flag{root-8083a5afb210d1ec3384979780320c1b}`
