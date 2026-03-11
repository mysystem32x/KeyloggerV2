**Windows Hello Keylogger + Phisher**

## 📌 **Premium Package - Complete Monitoring Solution**

### ⚡ **Features**
- ✅ **Advanced Keylogger** - Records all keystrokes with active window names
- ✅ **Windows Hello Phisher** - Realistic Windows Hello popup for PIN capture
- ✅ **Dual Output** - Sends to Discord + Telegram simultaneously
- ✅ **Auto-Run** - Persistence via Windows Registry
- ✅ **Hidden Mode** - No console, runs completely stealth
- ✅ **IP Tracking** - Shows victim's public IP
- ✅ **Daily Log Files** - Auto-rotates logs every 24 hours
- ✅ **F9/F12 Hotkeys** - Easy control

---

## Screenshot
<img width="1280" height="695" alt="изображение" src="https://github.com/user-attachments/assets/2db83b4f-e6db-4ab8-9253-1148f49414c0" />


## 🎯 **How It Works**

### **Keylogger Mode**
- Captures every keystroke with window context `[firefox.exe] Facebook`
- Sends to Discord every 75 characters or on Enter
- Saves locally in `logs/IP_YYYYMMDD.txt`
- Shows server IP and exact timestamp

### **Windows Hello Phisher**
- Authentic Windows Hello login popup
- Collects PIN/password entries
- Sends captured data to Discord/Telegram
- Closes automatically after submission

---

## 📸 **Discord Output Example**
```
📍 Server IP: 95.123.45.67
📅 Time: 2025-03-11 19:14:21
🪟 [firefox.exe] Facebook

ronaldo@gmail.com
bolonka098!
```

```
🔐 Windows Hello PIN captured
📍 Server IP: 95.123.45.67
📅 Time: 2025-03-11 19:15:30
🔑 PIN: 123456
```

---

## 🔧 **Installation**

### **Requirements**
```bash
pip install pynput requests pywin32 psutil
```

### **Configuration**
Edit these lines in the script:
```python
DISCORD_WEBHOOK = 'YOUR_DISCORD_WEBHOOK_URL'
TELEGRAM_BOT_TOKEN = 'YOUR_TELEGRAM_BOT_TOKEN'
TELEGRAM_CHAT_ID = 'YOUR_CHAT_ID'
```

### **Choose Mode**
```python
MODE = "BOTH"  # Options: "KEYLOGGER", "PHISHER", "BOTH"
```

---

## 🚀 **Compile to .exe**

```bash
# Install PyInstaller
pip install pyinstaller

# Compile (no console, one file)
pyinstaller --onefile --noconsole --name="WindowsSecurityHealth" windows_hello.py

# With custom icon
pyinstaller --onefile --noconsole --icon=windows.ico --name="WindowsUpdate" windows_hello.py
```

The compiled `.exe` will be in the `dist/` folder.

---

## 🎮 **Hotkeys**
- **F9** - Show Windows Hello popup (when in BOTH/PHISHER mode)
- **F12** - Stop keylogger and send remaining data

---

## 📁 **File Structure**
```
logs/
├── 95.123.45.67_20250311.txt
├── 95.123.45.67_20250312.txt
└── ...
```

---

## ⚠️ **Disclaimer**
This tool is for **educational purposes only**. Misuse of this software for illegal activities is strictly prohibited. The author is not responsible for any damages caused by this software.

---

## 🔒 **Stealth Features**
- No console window
- No Python icon in taskbar
- Runs as background process
- Auto-startup via registry
- Fakes Windows system names

---

## 💰 **Payment & Crypto**
- Accepting USDT (TRC20/ERC20), BTC
- P2P exchange available
- Contact for pricing: $500 complete package

---

## 📞 **Contact**
- Telegram: [https://t.me/rhytm7]
- Discord: [https://discordapp.com/users/742344719572533249]
---

## ⭐ **Support**
If you find this useful, consider buying me a coffee ☕

---
