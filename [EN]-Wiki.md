
# 🤖 Bot React

**Bot React** is a Facebook reaction automation tool built with **Google Apps Script**.  
With this bot, you can automatically react (LIKE, LOVE, WOW, CARE, etc.) to Facebook posts using your account cookies.  

👉 Latest version: **v1.3** 🎉

---

## 🚀 Features
- Multi-reaction support (LIKE, LOVE, WOW, HAHA, SAD, ANGRY, CARE)  
- Auto-follow option (true/false)  
- Cookie input via direct paste or Pastebin link  
- More stable (uses `www.facebook.com` instead of `mbasic`)  
- Bilingual comments (Indonesian & English)  

---

## 📝 Changelog

### v1.3
- Updated tool version to **1.3**  
- Domain changed from `mbasic.facebook.com` → `www.facebook.com`  
- Added `auto_follow` option (default: true)  
- Multi-reaction support in `reactType`  
- Expanded reaction table (`reactTable`) with name, ID, and emoji  
- Cleaner code & bilingual comments  
- Improved `Request (Req)` class  

### v1.2
- Initial public version  
- Used `mbasic.facebook.com`  
- Limited to single reaction type  

---

## ⚙️ How to Use

### 1. Copy code to Google Apps Script
- Open [Google Apps Script](https://script.google.com/).  
- Create a new project and paste the contents of `bot.gs`.  

### 2. Configure settings
Find this section in the code:
```javascript
const auto_follow = true;
const config = {
  cookie: "xxx",
  reactType: [1,16,2,3],
};
```

- **cookie** → insert your Facebook cookies  
  Example (direct):  
  ```javascript
  cookie: "sb=xxxx; datr=xxxx; c_user=xxxx;"
  ```  
  Or via Pastebin (raw link):  
  ```javascript
  cookie: "https://pastebin.com/raw/xxxx"
  ```  
- **reactType** → choose reaction types (see table below)  
- **auto_follow** → set to `false` if you don’t want automatic follow  

### 3. Run the Bot
- Click **Run** in Google Apps Script.  
- The bot will automatically react according to your settings.  

---

## 😎 Reaction Table

| Reaction Name | React ID | Emoji |
|---------------|----------|-------|
| LIKE          | 1        | 👍 |
| LOVE          | 2        | ❤ |
| WOW           | 3        | 😮 |
| HAHA          | 4        | 😆 |
| SAD           | 7        | 😢 |
| ANGRY         | 8        | 😡 |
| CARE          | 16       | 🤗 |

---

## 💬 Support & Contact

For issues or questions, contact the developer:  
- [Facebook](https://www.facebook.com/dementorize)  
- [Telegram](https://t.me/Rizemary)  
- [Instagram](https://instagram.com/dementorize)  

### 💰 Support Development
If you find Bot React useful, support the project with a donation:  
- [BuyMeACoffee](https://buymeacoffee.com/zonenathan)  
- [PayPal](https://paypal.me/Rizemary)  
- [Ko-Fi](https://ko-fi.com/zonenathan)  
- [Trakteer](https://trakteer.id/d.izzy)  
- [Saweria](https://saweria.co/zeryuu)  
- [Nyawer](https://nyawer.co/zeryuu)  
