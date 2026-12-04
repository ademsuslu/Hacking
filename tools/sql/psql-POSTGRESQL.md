İşte `psql` komut satırında en sık ihtiyaç duyacağınız işlemler ve bunların markdown formatında karşılıkları.

### 🐘 psql Temel Komutlar

| İşlem | Komut | Açıklama |
| :--- | :--- | :--- |
| **Veritabanlarını Listeleme** | `\l` veya `\list` | Mevcut tüm veritabanlarını listeler. `\l+` komutu daha fazla ayrıntı (boyut, açıklama vb.) gösterir. |
| **Veritabanına Bağlanma** | `\c veritabani_adi` | Mevcut `psql` oturumunda başka bir veritabanına geçiş yapar. Alternatif olarak, `psql -d veritabani_adi` komutu ile doğrudan bağlanabilirsiniz. |
| **Tabloları Listeleme** | `\dt` | Mevcut veritabanındaki kullanıcı tablolarını listeler (sistem tabloları hariç). |
| **Tablodaki Tüm Verileri Çekme** | `SELECT * FROM tablo_adi;` | Belirtilen tablodaki tüm satırları ve sütunları getirir. Sorgu sonunda noktalı virgül (`;`) kullanmayı unutmayın. |

> **Not:** `\dt` komutu yalnızca mevcut `search_path` içindeki tabloları gösterir. Farklı bir şemadaki tabloları listelemek için `\dt şema_adi.*` kullanabilirsiniz. Ayrıca `SELECT * FROM tablo_adi LIMIT 10;` gibi bir `LIMIT` ifadesi ekleyerek çok büyük tablolarda yalnızca ilk 10 satırı görüntüleyebilirsiniz.
