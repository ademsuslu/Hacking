# sudomain fuzzing

```bash
wfuzz -c -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-20000.txt -u https://10.129.117.161 -H "Host: FUZZ.redcross.htb" --hw 28 --hc 400
```

## `--hw 28` ve `--hc 400` Nedir?

Bunlar **wfuzz'un filtreleme (hide) parametreleridir**. Amaç: "Bu özelliklere sahip yanıtları sonuç listesinden **gizle**" demek. Yani gereksiz gürültüyü (geçersiz vhost'ların aynı yanıtlarını) eleyip sadece anlamlı sonuçları görmek için kullanılır.

### 🔤 Kısaltmaların Açılımı

| Parametre | Açılım | Anlamı |
|:---|:---|:---|
| `--hw` | **h**ide **w**ords | Kelime sayısı (Word) eşleşenleri gizle |
| `--hc` | **h**ide **c**ode | HTTP durum kodu (Code) eşleşenleri gizle |
| `--hh` | **h**ide **h**ars | Karakter sayısı (Chars) eşleşenleri gizle |
| `--hl` | **h**ide **l**ines | Satır sayısı (Lines) eşleşenleri gizle |

> Not: `-c` (küçük c) wfuzz'ta **renkli çıktı** demektir. `--hc` ise **hide code**'dur. Karıştırmayın!
