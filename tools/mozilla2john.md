# mozilla2john

**.thunderbird** içinden aldığımız `key3.db` 


```bash
mozilla2john key3.db > key3.db.john
```

**crack**

```bash
john key3.db.john -w /usr/share/wordlists/rockyou.txt
```