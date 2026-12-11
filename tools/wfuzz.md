# sudomain fuzzing

```bash
wfuzz -c -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-20000.txt -u https://10.129.117.161 -H "Host: FUZZ.redcross.htb" --hw 28 --hc 400
```
