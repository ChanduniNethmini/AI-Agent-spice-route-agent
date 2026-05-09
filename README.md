# 🌶️ Spice Route Agent

> AI-powered lead generation & outreach agent for Sri Lankan spice exporters —
> finds European buyers, sends personalized emails, and tracks everything in Google Sheets.

![Python](https://img.shields.io/badge/Python-3.11+-blue?logo=python)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4o-412991?logo=openai)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)

---

## 📖 Overview

**Spice Route Agent** is an autonomous AI agent that runs daily to find potential
European buyers for Sri Lankan spices — including wholesalers, importers, Asian
grocery stores, and restaurants. It then sends personalized outreach emails, handles
replies, and presents everything in a live web dashboard.

Inspired by the ancient spice trade routes that connected Sri Lanka to Europe for
centuries — now powered by AI.

---

## ✨ Features

### 🔍 Phase 1 — Lead Finder
- Autonomously browses Europages, Kompass, Google Maps & Google Search
- Targets UK, Germany, France, Netherlands & Scandinavia
- Finds spice importers, wholesalers, Asian grocery stores & food businesses
- Saves all leads to Google Sheets with full details

### 📧 Phase 2 — Email Outreach
- Sends personalized cold emails via Gmail SMTP (free)
- AI-generated emails tailored to each business type
- Tracks email status (sent, opened, replied) in Google Sheets
- Auto-replies to incoming responses using GPT-4o

### 📊 Dashboard
- Live web dashboard (Streamlit)
- Leads found today vs. total
- Emails sent, opened & replied
- Full leads table with filters
- Daily summary report

---

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| Agent Brain | OpenAI GPT-4o |
| Web Browsing | Playwright + SerpAPI |
| Email Sending | Gmail SMTP (free) |
| Lead Storage | Google Sheets API |
| Dashboard | Streamlit |
| Scheduler | Python `schedule` |
| Language | Python 3.11+ |

---

## 📁 Project Structure

```
spice-route-agent/
│
├── agent/
│   ├── __init__.py
│   ├── browser.py          # Playwright web browsing & scraping
│   ├── lead_finder.py      # Lead discovery logic
│   ├── email_sender.py     # Gmail SMTP outreach
│   ├── email_reader.py     # Inbox monitoring & auto-reply
│   └── summarizer.py       # Daily summary generator
│
├── integrations/
│   ├── __init__.py
│   ├── openai_client.py    # GPT-4o wrapper
│   ├── google_sheets.py    # Sheets read/write
│   └── gmail.py            # Gmail SMTP & IMAP
│
├── dashboard/
│   ├── app.py              # Streamlit dashboard
│   └── components/         # UI components
│
├── config/
│   ├── settings.py         # Configuration loader
│   └── prompts.py          # AI prompt templates
│
├── data/
│   └── leads_backup/       # Local CSV backups
│
├── logs/
│   └── agent.log           # Daily run logs
│
├── main.py                 # Entry point & scheduler
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.11+
- OpenAI API key
- Google account (Gmail)
- Google Cloud project (for Sheets API — free tier)

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/spice-route-agent.git
cd spice-route-agent
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
playwright install chromium
```

### 3. Set up environment variables

```bash
cp .env.example .env
```

Edit `.env` with your credentials:

```env
# OpenAI
OPENAI_API_KEY=sk-...

# Gmail
GMAIL_ADDRESS=your@gmail.com
GMAIL_APP_PASSWORD=xxxx-xxxx-xxxx-xxxx

# Google Sheets
GOOGLE_SHEET_ID=your_sheet_id_here
GOOGLE_CREDENTIALS_FILE=config/google_credentials.json

# Agent Settings
TARGET_COUNTRIES=UK,Germany,France,Netherlands,Sweden
TARGET_MARKETS=spice importers,Asian grocery stores,restaurants
RUN_HOUR=8
RUN_DURATION_HOURS=5
```

### 4. Set up Google Sheets API

1. Go to [Google Cloud Console](https://console.cloud.google.com)
2. Create a new project → Enable **Google Sheets API**
3. Create a **Service Account** → Download JSON credentials
4. Place the JSON file at `config/google_credentials.json`
5. Share your Google Sheet with the service account email

### 5. Set up Gmail App Password

1. Go to your Google Account → Security
2. Enable **2-Step Verification**
3. Go to **App Passwords** → Generate one for "Mail"
4. Paste it in your `.env` as `GMAIL_APP_PASSWORD`

### 6. Run the agent

```bash
# Run immediately (for testing)
python main.py --run-now

# Run on schedule (8AM daily)
python main.py --schedule

# Launch dashboard only
streamlit run dashboard/app.py
```

---

## 📊 Google Sheet Structure

The agent automatically creates and manages these columns:

| Column | Description |
|---|---|
| Company Name | Business name |
| Email | Contact email |
| Website | Company website |
| Country | European country |
| Business Type | Importer / Grocery / Restaurant |
| Source | Where lead was found |
| Date Found | Auto-filled date |
| Email Status | Not Sent / Sent / Replied |
| Date Emailed | When outreach was sent |
| Notes | AI-generated notes |

---

## ⚠️ Legal & Compliance Notes

- **GDPR**: This tool is designed for **B2B outreach only**. Always include an
  unsubscribe option in emails and your business contact details.
- **Email limits**: Gmail free allows ~500 emails/day. The agent is rate-limited
  to stay within this.
- **Respectful scraping**: The browser includes delays between requests to avoid
  overloading websites.

---

## 🗓️ Roadmap

- [x] Phase 1: Lead finder with Google Sheets integration
- [x] Phase 2: Gmail outreach & auto-reply
- [ ] Phase 3: Email open tracking
- [ ] Phase 4: WhatsApp Business outreach
- [ ] Phase 5: Multi-language emails (German, French, Dutch)
- [ ] Phase 6: CRM integration (HubSpot free tier)

---

## 🤝 Contributing

Pull requests are welcome! For major changes, please open an issue first.

---

## 📄 License

MIT License — free to use and modify for your business.

---

## 🌍 About

Built for Sri Lankan spice exporters looking to reach European markets.
Sri Lanka produces some of the world's finest cinnamon, pepper, cardamom,
cloves and turmeric — this agent helps connect those products with the
right buyers across Europe.

*"The spice routes of old are now digital."* 🌶️
