# 📬 MailPilot — AI-Powered Gmail Assistant

MailPilot is a self-hosted web app that connects to your Gmail inbox and uses an LLM to **automatically categorize, summarize, and draft replies** to your unread emails — so you spend less time triaging your inbox and more time on what matters.

> Built as a backend-focused project: Gmail API integration, OAuth2 authentication, and LLM-driven email intelligence are all custom-built. The UI is a lightweight template used purely as a display layer for the backend logic.

---

## Features

- Secure Gmail OAuth2 login — connects to your own inbox, no third-party data storage
- Automatic categorization — every unread email is classified into `LinkedIn`, `IEEE`, `ChatGPT`, `Jobs`, `Promotions`, `Spam`, `Newsletter`, or `Other`
- AI summaries — get the gist of a long email in 2–3 sentences
- AI-drafted replies — a ready-to-edit professional reply, generated on demand
- Archive / Delete — act on emails directly from the app, synced back to Gmail
- Gmail label sync — categories can be pushed back as real Gmail labels (`AI/<category>`) via a standalone organiser script
- On-demand refresh — re-fetch and re-classify your latest unread mail anytime

---

## How It Works

1. **Authentication** — `InstalledAppFlow` handles the OAuth2 handshake with Google, caching the token locally (`token.json`) and auto-refreshing it when expired.
2. **Fetching** — the Gmail API pulls the latest unread messages from the inbox (subject, sender, and snippet).
3. **Classification** — each email's metadata is sent to an LLM (Groq's `llama-3.3-70b-versatile`) with a constrained prompt that forces a single-category response. Any unexpected output falls back safely to `Other`.
4. **Action Layer** — summary, reply, archive, and delete requests all hit dedicated Flask API routes that call the Gmail API in real time (no data is persisted).

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python, Flask |
| Auth | Google OAuth 2.0 (`google-auth-oauthlib`) |
| Email | Gmail API (`google-api-python-client`) |
| AI | Groq API — LLaMA 3.3 70B |
| Frontend | HTML / CSS / JavaScript (template UI — not the focus of this project) |

---

## Project Structure

```text
mailpilot/
├── app.py                     # Flask app: routes, Gmail API calls, AI calls
├── organiser.py               # Standalone CLI script: bulk-categorize + apply Gmail labels
├── templates/
│   └── index.html             # Frontend template
├── Images/
│   ├── AI_Summary.png
│   ├── Archived.png
│   ├── Delete.png
│   ├── Draft_Reply.png
│   └── Working_Display.png
├── .env                       # GROQ_API_KEY (not committed)
├── credentials.json           # Google OAuth client secret (not committed)
├── token.json                 # Cached OAuth token (not committed)
└── README.md
```

---

## Screenshots

| Feature | Screenshot |
|---------|------------|
| Main Interface | `Images/Working_Display.png` |
| AI Email Summary | `Images/AI_Summary.png` |
| AI Draft Reply | `Images/Draft_Reply.png` |
| Archive Email | `Images/Archived.png` |
| Delete Email | `Images/Delete.png` |

---

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/MailPilot.git
cd MailPilot
```

### 2. Install dependencies

```bash
pip install flask google-api-python-client google-auth-httplib2 google-auth-oauthlib groq python-dotenv
```

### 3. Get a Groq API Key

- Sign up at **https://console.groq.com**
- Generate a free API key

### 4. Create a `.env` file

```env
GROQ_API_KEY=your_groq_api_key_here
```

### 5. Configure Gmail API Credentials

- Create a project in **Google Cloud Console**
- Enable the **Gmail API**
- Configure the OAuth consent screen
- Add yourself as a test user
- Download the OAuth Client credentials as `credentials.json`
- Place `credentials.json` in the project root

### 6. Run the application

```bash
python app.py
```

Open:

```
http://127.0.0.1:5000
```

On the first run, Google will ask you to authorize Gmail access. A local `token.json` file will be generated for future sessions.

### Optional: Apply Gmail Labels

```bash
python organiser.py
```

This scans unread emails, classifies them, and applies real Gmail labels in the format:

```
AI/<category>
```

---

## Known Limitations

- **30-email fetch limit** — only the latest 30 unread emails are retrieved (`maxResults=30`); pagination is not yet implemented.
- **Sequential AI requests** — emails are processed one at a time with a fixed delay (`time.sleep(2.5)`) to remain within Groq's free-tier rate limits.
- **No caching/database** — every refresh re-fetches and re-processes emails from scratch.
- **Fixed categories** — classification is limited to eight predefined categories.
- **Single-user application** — designed for one Gmail account using a local OAuth flow.
- **No direct send functionality** — generated replies must be copied into Gmail manually.

---

## Future Improvements

- Add SQLite/MySQL caching to avoid repeated AI processing
- Batch or parallelize AI requests for faster classification
- Fetch full email bodies for richer summaries and replies
- Add pagination or infinite scrolling for larger inboxes
- Send replies directly using the Gmail API
- Support multi-user authentication through a web OAuth flow
- Allow users to define custom email categories
- Introduce a background scheduler (Celery + Redis) for automatic inbox processing
- Secure OAuth tokens and API keys using encrypted storage or a secrets manager

---
