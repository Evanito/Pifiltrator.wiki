**autocrack.sh** is a shell file contained in the same folder as pifiltrate.py

It is meant to contain custom code to run after successfully infiltrating a network, and can range from starting a nmap scan, running another program, or anything else you can code.

The autocrack.sh file is created automatically the first time you run pifiltrate.py with the argument `--autocrack` or `-ac` but you can always create it manually.

---
###Examples:
---
#### Example: nmap scan
autocrack.sh - requires nmap to be installed
```
nmap -oX nmapscan.xml -sn 192.168.1.0/24
```
Checks local network for any hosts, then saves results to nmapscan.xml

---
#### Example: Sn1per scan
autocrack.sh - requires [Sn1per to be installed](https://github.com/1N3/Sn1per)
```
echo 192.168.1.0/24 > targets.txt
./sniper targets.txt airstrike report
```
Report will be saved to the 'loot' directory