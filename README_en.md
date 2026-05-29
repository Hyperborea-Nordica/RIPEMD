RIPEMD (RIPE-MD) Windows CLI Utility
====================================

This is a small Windows command‑line utility for computing the RIPEMD (128‑bit) hash from Bruce Schneier's “Applied Cryptography” sources. It compiles with GCC and supports hashing files and standard input, plus the original self‑tests.

Important: RIPEMD is a cryptographic hash, not an encryption algorithm. There is no “decrypt”. You can hash and verify integrity by comparing digests.

Features
- Compute RIPEMD digest of files
- Read from stdin (no args or file "-")
- Hash a literal string via `-sSTRING`
- Original test modes: `-t` (speed test), `-a` (ASCII suite), `-x` (hex suite)

Build (Windows, GCC)
Run in PowerShell from the project root `C:\proj\sch_hashes\RIPEMD`:

```powershell
gcc -O2 -std=c89 -o ripemd.exe RIPE-MD.C
```

Usage
```text
ripemd [-sSTRING] [-t|-a|-x] [FILE ...]
ripemd -h|--help

Notes:
- With no FILE, or with FILE '-', data is read from standard input.
- Output format for file input follows the original test program (verbose "messagefile" + "hashcode" lines).
- Stdin-only prints the bare 32-hex-character digest on a single line.
```

Examples
- Hash a file:
```powershell
./ripemd.exe example.bin
```

- Hash multiple files:
```powershell
./ripemd.exe a.txt b.txt c.txt
```

- Hash a literal string (no trailing newline added):
```powershell
./ripemd.exe -sabc
```

- Hash data from stdin (PowerShell):
```powershell
"abc" | ./ripemd.exe -
# or simply (stdin mode when no args):
"abc" | ./ripemd.exe
```

Self‑Tests
- Speed test:
```powershell
./ripemd.exe -t
```
- ASCII test suite and binary sample:
```powershell
./ripemd.exe -a
```
- Hex suite (expects testN.hex files present):
```powershell
./ripemd.exe -x
```

Notes on Output Compatibility
This utility is based on the original educational implementation and retains its verbose file-hashing output for compatibility with the included tests. For automation, prefer stdin mode which prints only the 32‑char digest.

Security Notice
This is a historical RIPEMD (128-bit) reference implementation from 1992, provided for educational and compatibility purposes. For modern applications use stronger, standardized hashes (e.g., SHA‑256 or RIPEMD‑160 as appropriate) from maintained cryptographic libraries.

Russian documentation: [README.md](README.md). Quick start: [QUICKSTART_en.md](QUICKSTART_en.md) / [QUICKSTART.md](QUICKSTART.md).
