
# 🤖 Bot React

**Bot React** adalah alat otomatisasi reaksi Facebook yang dibuat dengan **Google Apps Script**.  
Dengan bot ini, kamu bisa secara otomatis memberi reaksi (SUKA, SUPER, WOW, PEDULI, dll.) ke postingan Facebook menggunakan cookie akunmu.  

👉 Versi terbaru: **v1.3** 🎉

---

## 🚀 Fitur
- Mendukung multi-reaksi (SUKA, SUPER, WOW, HAHA, SEDIH, MARAH, PEDULI)  
- Opsi auto-follow (true/false)  
- Input cookie bisa langsung atau melalui link Pastebin  
- Lebih stabil (menggunakan `www.facebook.com` alih-alih `mbasic`)  
- Komentar kode bilingual (Indonesia & Inggris)  

---

## 📝 Catatan Perubahan

### v1.3
- Update versi menjadi **1.3**  
- Domain diubah dari `mbasic.facebook.com` → `www.facebook.com`  
- Penambahan opsi `auto_follow` (default: true)  
- Dukungan multi-reaksi di `reactType`  
- Tabel reaksi (`reactTable`) diperluas dengan nama, ID, dan emoji  
- Kode lebih rapi & komentar bilingual  
- Peningkatan pada class `Request (Req)`  

### v1.2
- Versi publik awal  
- Masih menggunakan `mbasic.facebook.com`  
- Hanya mendukung satu jenis reaksi  

---

## ⚙️ Cara Penggunaan

### 1. Salin kode ke Google Apps Script
- Buka [Google Apps Script](https://script.google.com/).  
- Buat project baru dan paste isi file `bot.gs`.  

### 2. Konfigurasi pengaturan
Cari bagian kode berikut:
```javascript
const auto_follow = true;
const config = {
  cookie: "xxx",
  reactType: [1,16,2,3],
};
```

- **cookie** → masukkan cookie Facebook-mu  
  Contoh (langsung):  
  ```javascript
  cookie: "sb=xxxx; datr=xxxx; c_user=xxxx;"
  ```  
  Atau via Pastebin (link raw):  
  ```javascript
  cookie: "https://pastebin.com/raw/xxxx"
  ```  
- **reactType** → pilih jenis reaksi (lihat tabel di bawah)  
- **auto_follow** → ubah ke `false` jika tidak ingin follow otomatis  

### 3. Jalankan Bot
- Klik **Run** di Google Apps Script.  
- Bot akan otomatis memberi reaksi sesuai pengaturanmu.  

---

## 😎 Tabel Reaksi

| Nama Reaksi | ID Reaksi | Emoji |
|-------------|-----------|-------|
| SUKA        | 1         | 👍 |
| SUPER       | 2         | ❤ |
| WOW         | 3         | 😮 |
| HAHA        | 4         | 😆 |
| SEDIH       | 7         | 😢 |
| MARAH       | 8         | 😡 |
| PEDULI      | 16        | 🤗 |

---

## 💬 Kontak & Dukungan

Jika ada masalah atau pertanyaan, hubungi developer:  
- [Facebook](https://www.facebook.com/dementorize)  
- [Telegram](https://t.me/Rizemary)  
- [Instagram](https://instagram.com/dementorize)  

### 💰 Dukung Pengembangan
Jika kamu merasa Bot React bermanfaat, dukung project ini dengan donasi:  
- [BuyMeACoffee](https://buymeacoffee.com/zonenathan)  
- [PayPal](https://paypal.me/Rizemary)  
- [Ko-Fi](https://ko-fi.com/zonenathan)  
- [Trakteer](https://trakteer.id/d.izzy)  
- [Saweria](https://saweria.co/zeryuu)  
- [Nyawer](https://nyawer.co/zeryuu)  
