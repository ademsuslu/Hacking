## eğer zip file içinde plaintext olarak base64 ise bu yöntemle önce zipleriz sonra unzip edilir.

```bash
cd ~/cwes/node

# base64 -> gerçek zip
base64 -d myplace.backup > myplace.zip
```

# kontrol
```bash
file myplace.zip          # → Zip archive data
xxd myplace.zip | head -1 # → 504b 0304 ...
```
# içeriği listele
```bash
unzip -l myplace.zip
```

# çıkar
```bash
mkdir -p backup_extract
unzip myplace.zip -d backup_extract
```
