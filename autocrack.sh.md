#autocrack.sh
**autocrack.sh** is a shell file contained in the same folder as pifiltrate.py

It is meant to contain custom code to run after successfully infiltrating a network, and can range from starting a nmap scan, running another program, or anything else you can code.

The autocrack.sh file is created automatically the first time you run pifiltrate.py with the argument `--autocrack` or `-ac` but you can always create it manually.

---
## Example: nmap scan
autocrack.sh
```
nmap -oX nmapscan.xml -sn 192.168.1.0/24
```
