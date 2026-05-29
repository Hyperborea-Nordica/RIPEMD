Quick Start
===========

Build (Windows, GCC)
1) Open PowerShell in `C:\proj\sch_hashes\RIPEMD`
2) Run:
```powershell
gcc -O2 -std=c89 -o ripemd.exe RIPE-MD.C
```

Basic Usage
- Hash a file:
```powershell
./ripemd.exe file.bin
```

- Hash stdin (prints only the digest):
```powershell
"abc" | ./ripemd.exe
# or
"abc" | ./ripemd.exe -
```

- Hash a literal string (no newline):
```powershell
./ripemd.exe -sabc
```

Self-tests
- Speed test:
```powershell
./ripemd.exe -t
```
- ASCII test suite (and a sample binary case):
```powershell
./ripemd.exe -a
```
- Hex suite (requires `test*.hex` files):
```powershell
./ripemd.exe -x
```

Help
```powershell
./ripemd.exe -h
```

Full docs: [README_en.md](README_en.md). Russian: [QUICKSTART.md](QUICKSTART.md).
