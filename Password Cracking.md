# [Passwords](https://tryhackme.com/room/attacks-on-ecrypted-files-aoc2025-asdfghj123) - A Cracking Christmas

Platform: ![TryHackMe](https://img.shields.io/badge/TryHackMe-1abc9c?style=flat-square) | Perspective: Attacker

Cracking password-protected PDF and ZIP files with dictionary attacks (pdfcrack, John the Ripper, 7-Zip)

## Scenario

Sir Carrotbane finds a locked PDF and ZIP labeled "North Pole Asset List" buried on a compromised server, rumored to hold fragments of Santa's gift registry. The goal is to recover both passwords and read the contents, using nothing but a wordlist and the file's own metadata.

## Background

Attackers don't break the encryption itself, that would take far too long against anything modern. They guess the password instead. A dictionary attack tries a precompiled wordlist, often built from leaked breach passwords and predictable patterns like name-and-date combinations, and it succeeds quickly whenever the target reused a weak password somewhere in that history. A brute-force attack tries every possible character combination instead, which guarantees a result eventually but gets exponentially slower as password length and complexity grow. A mask attack narrows that search to a known format, such as `?l?l?l?d?d` for three lowercase letters followed by two digits, to cut the search space down when there's some idea of how the password is structured.

In practice attackers work through these in order: a generic wordlist first, then a more targeted one built around the target's own naming conventions if that fails, then a mask or incremental attack on short passwords, with GPU acceleration brought in if the algorithm allows it. PDF and ZIP also use different key derivation schemes, which is part of why they need different tools.

## Walkthrough

I connected over SSH and moved into the `Desktop` directory, where `flag.pdf` and `flag.zip` were sitting.

**1. Confirming the file types.** Ran `file` on both before picking a tool, since the format decides what's worth trying:

```
ubuntu@tryhackme:~/Desktop$ file flag.pdf
flag.pdf: PDF document, version 1.7, 1 page(s)
ubuntu@tryhackme:~/Desktop$ file flag.zip
flag.zip: Zip archive data, at least v2.0 to extract, compression method=AES Encrypted
```

The zip's output already flagged it as AES-encrypted, which mattered later.

**2. Cracking the PDF.** Used `pdfcrack`, which works directly against a PDF with no separate hash-extraction step:

```
pdfcrack -f flag.pdf -w /usr/share/wordlists/rockyou.txt
```

`-f` is the target file, `-w` is the wordlist. The password came back almost instantly: `naughtylist`.

With the password in hand, I just double-clicked `flag.pdf` and entered `naughtylist` at the prompt. The document viewer opened straight to the flag.

**Flag:** `THM{Cr4ck1ng_PDFs_1s_34$y}`

**3. Cracking the ZIP.** ZIP needs its password hash pulled into a format John can read first. Went with John over `fcrackzip` mainly because it's the tool I already know:

```
zip2john flag.zip > ziphash.txt
john --wordlist=/usr/share/wordlists/rockyou.txt ziphash.txt
```

`zip2john` extracts the hash from the zip's AES metadata. The wordlist run cracked it in under a second: `winter4ever`.

Same approach as the PDF: double-clicked `flag.zip`, extracted it with `winter4ever`, then opened the resulting `flag.txt` in a text editor.

**Flag:** `THM{Cr4ck1n6_z1p$_1s_34$yyyy}`

## Why it worked

- Both passwords were weak enough to sit in `rockyou.txt`, so a standard wordlist beat them in seconds with no tuning needed.
- Offline cracking never touches a login service, so there's no lockout threshold and no failed-auth alert to trip. Password strength is the only real control at that point.
- The ZIP's AES encryption raised the bar on the crypto itself, but none of that mattered once the password was the weak link.

## How I'd fix it

- Enforce long, random passwords (or a password manager) on anything protecting sensitive files, since dictionary attacks only work because people reuse predictable ones.
- Treat an encrypted file the same as any other asset needing access control. Encryption protects confidentiality in transit or at rest, it does nothing to stop an offline guessing attack once someone has the file.

## Detection Notes

Offline cracking never touches a login service, so there's no lockout counter and no failed-auth alert to trip. Whatever detection exists has to live on the endpoint, through process creation and resource telemetry instead of authentication logs.

The clearest signal is the tooling itself: `john`, `hashcat`, `fcrackzip`, `pdfcrack`, `zip2john`, `pdf2john.pl`, or `7z`/`qpdf` running with wordlist or mask flags (`--wordlist`, `-w`, `--rules`, `--mask`, `-a 3`, `-m`), or a command line referencing `rockyou.txt` or SecLists. Sysmon Event ID 1 captures this on Windows with the full command line attached, and `auditd` or an EDR agent does the same on Linux. Cracked passwords also leave artifacts behind in potfiles like `~/.john/john.pot` or `hashcat.potfile`, which are worth hunting for even after the fact.

GPU-accelerated cracking is louder still. A long-running `hashcat` or `john` process showing up in `nvidia-smi`, sustained high GPU utilization and power draw, or libraries like `libcuda.so` or `OpenCL.dll` loading unexpectedly are all signs of a serious cracking job rather than routine use. On the network side there's usually nothing to see once the wordlist is already on disk, but a large `rockyou.txt` download or a git clone of a wordlist repo shortly beforehand is a useful earlier indicator, along with package installs like `apt install john hashcat` picked up by EDR telemetry.

If something like this does get flagged, the response follows a standard pattern: isolate the host if the activity isn't authorized, capture the process list and the encrypted file before anything changes, preserve the wordlist, hash files, and shell history, and check what the cracked file actually exposed before closing out the investigation. If the access wasn't sanctioned, that's also the point to rotate whatever the recovered file protected.

## Q&A

**What's the difference between a dictionary attack and a brute-force/mask attack?**

A dictionary attack tries entries from a precompiled wordlist of likely passwords. A brute-force attack tries every possible character combination, and a mask attack narrows that search to a specific pattern (length, character types) to cut down the search space when the attacker has some idea how the password is structured.

**Why are PDF and ZIP passwords crackable offline in the first place?**

Because the password only protects the content, not the file itself. Once an attacker has the encrypted file, they can test password guesses locally against its key derivation function with no rate limit and no account lockout, since there's no server involved to enforce either.

**How would you detect this kind of activity on a monitored endpoint?**

Offline cracking produces no login failures, so the signal has to come from process creation and resource telemetry instead, things like `john`/`hashcat`/`pdfcrack` binaries launching, `--wordlist` or `--mask` flags, `rockyou.txt` being read, or sustained GPU load tied to one of those processes.

**How would you fix this one specifically?**

Nothing fixes a weak password after the fact except not using one. The real fix is upstream: enforce strong passwords on anything using password-based encryption, and treat password strength as the actual security boundary, since the encryption algorithm itself was never the weak point here.
