# 📬 MailPilot — AI-Powered Gmail Assistant

MailPilot is a self-hosted web app that connects to your Gmail inbox and uses an LLM to **automatically categorize, summarize, and draft replies** to your unread emails — so you spend less time triaging your inbox and more time on what matters.

> Built as a backend-focused project: Gmail API integration, OAuth2 authentication, and LLM-driven email intelligence are all custom-built. The UI is a lightweight template used purely as a display layer for the backend logic.

---

## Features

- ** Secure Gmail OAuth2 login** — connects to your own inbox, no third-party data storage
- ** Automatic categorization** — every unread email is classified into `LinkedIn`, `IEEE`, `ChatGPT`, `Jobs`, `Promotions`, `Spam`, `Newsletter`, or `Other`
- ** AI summaries** — get the gist of a long email in 2–3 sentences
- ** AI-drafted replies** — a ready-to-edit professional reply, generated on demand
- ** Archive / 🗑️ Delete** — act on emails directly from the app, synced back to Gmail
- ** Gmail label sync** — categories can be pushed back as real Gmail labels (`AI/<category>`) via a standalone organiser script
- ** On-demand refresh** — re-fetch and re-classify your latest unread mail anytime

---

##  How It Works

1. **Authentication** — `InstalledAppFlow` handles the OAuth2 handshake with Google, caching the token locally (`token.json`) and auto-refreshing it when expired.
2. **Fetching** — the Gmail API pulls the latest unread messages from the inbox (subject, sender, and snippet).
3. **Classification** — each email's metadata is sent to an LLM (Groq's `llama-3.3-70b-versatile`) with a constrained prompt that forces a single-category response. Any unexpected output falls back safely to `Other`.
4. **Action layer** — summary, reply, archive, and delete requests all hit dedicated Flask API routes that call the Gmail API in real time (no data is persisted).

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python, Flask |
| Auth | Google OAuth 2.0 (`google-auth-oauthlib`) |
| Email | Gmail API (`google-api-python-client`) |
| AI | Groq API — LLaMA 3.3 70B |
| Frontend | HTML / CSS / JS (template UI — not the focus of this project) |

---

##  Project Structure

```
mailpilot/
├── app.py             # Flask app: routes, Gmail API calls, AI calls
├── organiser.py       # Standalone CLI script: bulk-categorize + apply Gmail labels
├── templates/
│   └── index.html     # Frontend template (categories, email list, AI action panel)
├── .env                # GROQ_API_KEY (not committed)
├── credentials.json    # Google OAuth client secret (not committed)
├── token.json          # Cached OAuth token (not committed)
└── README.md
```

---

##  Setup

### 1. Clone the repo
```bash
git clone https://github.com/<your-username>/MailPilot.git
cd MailPilot
```

### 2. Install dependencies
```bash
pip install flask google-api-python-client google-auth-httplib2 google-auth-oauthlib groq python-dotenv
```

### 3. Get a Groq API key
- Sign up at [console.groq.com](https://console.groq.com)
- Generate a free API key

### 4. Create a `.env` file
```
GROQ_API_KEY=your_groq_api_key_here
```

### 5. Set up Gmail API credentials
- Go to [Google Cloud Console](https://console.cloud.google.com)
- Create a project → enable the **Gmail API**
- Configure the OAuth consent screen and add yourself as a test user
- Download the OAuth client credentials as `credentials.json` and place it in the project root

### 6. Run the app
```bash
python app.py
```
Visit **http://127.0.0.1:5000**

On first run, a browser window will prompt you to authorize Gmail access — this creates `token.json` for future sessions.

### Optional: bulk-label your inbox from the CLI
```bash
python organiser.py
```
This scans unread mail, classifies it, and applies real `AI/<category>` labels directly in Gmail.

---

##  Known Limitations

- **30-email cap per fetch** — `/api/emails` only pulls the most recent 30 unread messages at a time (Gmail API `maxResults=30`); there's no pagination for larger inboxes yet.
- **Sequential, rate-limited classification** — each email is classified one at a time with a fixed delay (`time.sleep(2.5)`) to stay within Groq's free-tier rate limits, so refreshing a full inbox can take noticeably long.
- **No caching** — every refresh re-classifies and re-summarizes from scratch; there's no database, so nothing is stored between sessions.
- **Fixed category taxonomy** — the 8 categories are hardcoded; anything that doesn't fit cleanly is bucketed as `Other`.
- **Single local user** — auth is designed for one Gmail account via a local OAuth flow, not multi-user/web-hosted deployment.
- **No auto-send** — draft replies must be manually copied and sent from Gmail; there's no "send" action from within the app.

---

## 🔮 Future Improvements

- Add a lightweight database (SQLite/MySQL) to cache categorizations and avoid re-processing on every refresh
- Parallelize/batch AI calls instead of sequential requests to speed up bulk classification
- Pull full email bodies (not just snippets) for richer, more accurate summaries and replies
- Add pagination / infinite scroll to handle inboxes beyond 30 unread emails
- Support sending replies directly from the app via the Gmail API `send` endpoint
- Move to a proper web OAuth flow (instead of local server) to support hosted, multi-user deployment
- Add user-configurable/custom categories instead of a hardcoded list
- Introduce a background scheduler (e.g., Celery + Redis) for periodic auto-categorization without manual refresh
- Encrypt or vault-store OAuth tokens and API keys instead of plaintext local files

---
