<div align="center">

# 🛡️ Phishing Detection System
### AI-Powered Real-Time Email Phishing Detection System

[![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://www.java.com)
[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.15-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)](https://tensorflow.org)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://mysql.com)
[![Flask](https://img.shields.io/badge/Flask-3.0-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com)
[![Chrome](https://img.shields.io/badge/Chrome_Extension-MV3-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://developer.chrome.com)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)
[![Stars](https://img.shields.io/github/stars/himanshuprakash-cyber/Phishing-Detection-System?style=for-the-badge&color=yellow)](https://github.com/himanshuprakash-cyber/Phishing-Detection-System/stargazers)

**Phishing Detection System** monitors your Gmail inbox in real time, scans every URL using multi-layer AI detection,
and blocks phishing threats before you click — with instant browser notifications and a live dashboard.

[🚀 Quick Start](#-quick-start) · [✨ Features](#-features) · [🧠 How It Works](#-how-it-works) · [📸 Screenshots](#-screenshots) · [🛠️ Tech Stack](#%EF%B8%8F-tech-stack)

</div>

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 📧 **Gmail Monitoring** | Connects via IMAP, scans new emails every 2 minutes automatically |
| 🤖 **ML Detection** | Weka RandomForest + Naive Bayes ensemble classifier |
| 🧠 **CNN Visual Analysis** | TensorFlow screenshot analysis catches visual spoofing |
| 🛡️ **Chrome Extension** | Blocks HIGH_RISK domains & injects warning banners into Gmail |
| 🔔 **Live Notifications** | WebSocket-powered toast alerts & audio warnings |
| 📊 **Analytics Dashboard** | 5 live charts — threats per day, top domains, risk distribution |
| 📋 **Clipboard Monitor** | Real-time system clipboard scanning for URLs (WhatsApp/Discord) |
| 🌐 **Tab Interceptor** | Scans every tab opened in Chrome, not just blocked domains |
| 🤖 **Model Performance** | Live accuracy metrics (94.7%+) shown on dashboard |
| 🚨 **Email Alerts** | Sends Gmail notification when HIGH_RISK threat is detected |
| 🗄️ **Threat Intel Cache** | Caches VirusTotal & PhishTank results to eliminate rate limits |
| 🔍 **Explainable AI (XAI)**| Shows a "Why Was This Flagged?" breakdown for every threat |
| 📅 **WHOIS Check** | Detects zero-day phishing via domain age analysis |
| ✅ **Whitelist / 🚫 Blocklist** | Manual domain management from the dashboard |
| 📄 **PDF Reports** | One-click downloadable dark-themed security report |

---

## 🧠 How It Works
```text
Gmail Inbox (IMAP)
       ↓
 URL Extractor
       ↓
┌─────────────────────────────────────────┐
│          Multi-Layer Analysis           │
│ ① Weka ML ② CNN ③ VirusTotal          │
│ ④ PhishTank ⑤ WHOIS Domain Age        │
│ ⑥ Keyword Analysis ⑦ XAI Explanation   │
└─────────────────────────────────────────┘
       ↓
 Decision Engine → SAFE / SUSPICIOUS / HIGH_RISK
       ↓
┌──────────────┬──────────────┬───────────────┐
│   MySQL DB   │  Dashboard   │Chrome Extension│
│  (stored)    │  (live WS)   │   (blocked)   │
└──────────────┴──────────────┴───────────────┘
```

---

## 🚀 Quick Start

### Prerequisites
- Java 17+, Maven
- Python 3.11+
- MySQL 8.0
- Google Chrome

### 1. Clone
```bash
git clone https://github.com/himanshuprakash-cyber/Phishing-Detection-System.git
cd Phishing-Detection-System
```

### 2. Configure
```bash
cp src/main/resources/config.properties.template src/main/resources/config.properties
# Edit config.properties with your Gmail + API keys
```

### 3. Database Setup
```sql
CREATE DATABASE phishguard;
-- Run the schema from database/schema.sql
```

### 4. Python Service
```bash
cd python_service
pip install -r requirements.txt
python app.py
```

### 5. Java Backend
```bash
mvn clean package
# Or run Main.java from IntelliJ
```

### 6. Load Chrome Extension
```text
Chrome → Extensions → Developer Mode → Load Unpacked → select phishguard-extension/
```

### 7. Open Dashboard
```text
http://localhost:8080
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **Core Backend** | Java 17, Spark Java, Maven |
| **Machine Learning** | Weka 3.8 — RandomForest + Naive Bayes |
| **Deep Learning** | TensorFlow 2.15, Keras (CNN) |
| **Python API** | Flask 3.0, Flask-CORS |
| **Database** | MySQL 8.0 |
| **Frontend** | HTML5, CSS3, Vanilla JS, Chart.js |
| **Browser** | Chrome Extension (Manifest V3) |
| **Real-time** | Java-WebSocket (port 8081) |
| **Email** | Jakarta Mail (IMAP/SMTP) |
| **Threat Intel** | VirusTotal API v3, PhishTank API |
| **Reports** | iTextPDF 5 |

---

## 📁 Project Structure
```text
PhishGuard/
├── pom.xml                               # Maven project & dependencies
├── database/
│   └── schema.sql                        # MySQL schema definition
├── docs/
│   ├── PROJECT_OVERVIEW.md               # Architecture & feature overview
│   └── FILE_EXPLORER.md                  # Codebase file reference
├── scripts/
│   └── start-phishguard.bat              # Windows quick launcher
├── src/
│   ├── main/
│   │   ├── java/com/phishguard/
│   │   │   ├── Main.java                 # Entry point
│   │   │   ├── api/                      # Spark REST API & threat intel clients
│   │   │   ├── database/                 # MySQL DAOs & connection pool
│   │   │   ├── detection/                # URL, NLP, sender, visual & ML analyzers
│   │   │   ├── email/                    # Gmail IMAP monitor & URL extractor
│   │   │   ├── engine/                   # Decision, RiskScorer, XAI & Mitigation
│   │   │   ├── gui/                      # Swing/FlatLaf desktop UI
│   │   │   ├── monitor/                  # Clipboard URL monitor
│   │   │   ├── report/                   # Charts & PDF report builder
│   │   │   ├── utils/                    # Config, WHOIS, cache & helpers
│   │   │   └── websocket/                # Live alert WebSocket server
│   │   └── resources/
│   │       ├── dashboard.html            # Web dashboard
│   │       ├── keywords.txt              # Phishing keywords list
│   │       └── config.properties.template
│   └── test/java/com/phishguard/         # Phase 2 & thread-safety diagnostics
├── python_service/
│   ├── app.py                            # Flask CNN API
│   ├── train_cnn.py                      # Model training
│   └── requirements.txt
├── phishguard-extension/                 # Chrome MV3 Extension
│   ├── manifest.json
│   ├── background.js
│   └── popup.html
└── README.md
```

---

## 🔑 API Keys Required

| Service | Get Key At | Free Tier |
|---------|-----------|-----------|
| VirusTotal | [virustotal.com](https://virustotal.com) | 500 req/day |
| PhishTank | [phishtank.com](https://phishtank.com) | Unlimited |
| Gmail App Password | [myaccount.google.com](https://myaccount.google.com/apppasswords) | Free |

---

## 📜 License

MIT License — see [LICENSE](LICENSE) for details.

---

<div align="center">
Maintained by Himanshu Raj Prakash at <a href="https://github.com/himanshuprakash-cyber/Phishing-Detection-System">himanshuprakash-cyber/Phishing-Detection-System</a> · Licensed under the <a href="LICENSE">MIT License</a>.
</div>
