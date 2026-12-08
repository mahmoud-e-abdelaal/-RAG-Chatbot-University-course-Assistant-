# 🎓 University Course Assistant

A RAG chatbot that answers students' questions **from their own course material** (lectures, slides, documents), with the source of every answer. It runs on Telegram, Slack and Discord, in Arabic and English, and is built entirely with **n8n** workflows.

> Graduation capstone, AI & Automation Program.

![Architecture](docs/images/architecture.png)

## ✨ What it does

| Feature | Description |
|---|---|
| 💬 **Ask** | Ask any question about the course. The answer is built only from the retrieved lecture chunks and cites the source file and page. |
| 🛡️ **Safe refusal** | If the material has no answer, the bot says so instead of inventing one. |
| 📝 **Quiz** | `quiz <lecture> [n]` generates practice questions. `answer A C B ...` grades them with explanations. |
| 📎 **Lecture upload** | Send a PDF, PPTX or DOCX. The bot stores and indexes it, then returns a summary and practice questions. |
| ▶️ **YouTube** | Finds playlists and videos for a topic, and lets the course playlists be extended. |
| 🧠 **Memory** | Keeps short conversation context per student. |
| 📊 **Analytics** | A weekly report of the topics students struggle with. |
| 🔔 **Notifications** | Email notifications through Gmail or Outlook. |

## 🧱 Architecture

```
Student ── Telegram / Slack / Discord
              │
              ▼
        n8n gateway workflows (WF-10 / 11 / 12)
              │  identity, access, rate limit  (Supabase RPC)
              ▼
        RAG chatbot (WF-04) ──► embeddings + pgvector search (Supabase)
              │
              ▼
        Gemini  ──(fallback)──►  Groq
```

- **Orchestration:** n8n
- **Vector store and database:** Supabase (Postgres + pgvector)
- **LLM:** Google Gemini, with Groq as an automatic fallback
- **Document intake:** Google Drive watcher, text extraction, chunking and embeddings

## 🗂️ Workflows

| ID | Workflow | Purpose |
|---|---|---|
| WF-01 | Google Drive File Watcher | Detects new or changed lecture files |
| WF-02 | Document Processing | Extracts text and splits it into chunks |
| WF-03 | Embeddings & Vector Storage | Creates embeddings and stores them in Supabase |
| WF-04 | RAG Chatbot | Retrieval, answer generation, citations |
| WF-05 | Memory & Question Logging | Student context and question log |
| WF-06 | Weekly Analytics | Weekly difficulty report |
| WF-07 | Quiz Generator | Quizzes and grading |
| WF-08 | Error Monitoring | Error handling and alerts |
| WF-09 | RAG Evaluation | Quality testing of answers |
| WF-10 | Telegram Bot | Telegram gateway |
| WF-11 | Slack Bot | Slack gateway |
| WF-12 | Discord Bot | Discord gateway (slash commands) |
| WF-14 | YouTube Lecture Videos | Course playlists |
| WF-18 | Send Notification | Gmail / Outlook sender |
| WF-19 | YouTube Search | Playlist and video search |
| WF-20 | Lecture Upload & Study Pack | Upload, indexing, summary, quiz |

Workflow JSON files are in [`workflows/`](workflows/). Import them in n8n with **Import from file**.

## 🚀 Setup

1. **Supabase**: create a project, enable the `vector` extension, and run the SQL schema from [`sql/`](sql/).
2. **n8n**: import the workflows from `workflows/`, then create the credentials listed below.
3. **Credentials** (stored in n8n only, never in this repository):
   - Supabase API
   - Google Gemini and Groq API keys
   - Google Drive and Gmail or Outlook (OAuth)
   - Telegram Bot token
   - Slack bot token (scopes: `app_mentions:read`, `chat:write`, `im:history`, `im:read`, `im:write`, `files:read`)
   - Discord bot token (Header Auth `Authorization: Bot <token>`)
4. **Channels**
   - *Telegram:* create a bot with BotFather and attach the credential to WF-10.
   - *Slack:* create an app from a manifest, enable Event Subscriptions for `app_mention` and `message.im`, set the Request URL to the Slack Trigger production URL, then reinstall the app.
   - *Discord:* set the **Interactions Endpoint URL** to the WF-12 production webhook URL, then run `Register Discord Commands` once to create the slash commands.
5. **Publish** every workflow.

## 💬 Usage

| | Telegram | Slack | Discord |
|---|---|---|---|
| Ask | send a message | send a DM or mention the app | `/ask` |
| Quiz | `/quiz <lecture> 3` | `quiz <lecture> 3` | `/quiz` |
| Answer | `/answer A C B` | `answer A C B` | `/answer` |
| Videos | `/youtube topic` | `youtube topic` | `/youtube` |
| Upload | send a file | send a file | `/upload` with an attachment |
| Help | `/help` | `help` | `/help` |

## 🔐 Security notes

- No secrets are committed. All tokens live in n8n credentials.
- Discord requests are verified with Ed25519 signatures before processing, and unsigned requests are rejected.
- Student identity, enrollment and rate limits are checked in Supabase before any answer is produced.
- Private commands (quiz, answers, linking) are refused in public channels.

## 💰 Estimated running cost

Estimates from provider pricing pages checked in early December 2026. Prices change, so verify before budgeting.

| Item | Estimate |
|---|---|
| Gemini API (about 100 students) | about USD 15 per month |
| Supabase Pro | USD 25 per month |
| n8n Cloud Pro | about EUR 50 per month |

## ⚠️ Known limitations

- **Discord** works through slash commands only. It does not read normal chat messages or mentions, and the bot shows as offline because it has no persistent gateway connection.
- **Lecture upload** is verified on Telegram. Upload from Slack and Discord is still being debugged.
- The evaluation score for answer quality has not been published yet (WF-09).

## 👥 Team

- Abdelrahman Mohamed Attia Abdelwarith Mostafa
- Mahmoud Essam Sobhi
- Samia Yasser Ebrahim Elsayed
- Yousef Amgad Nagy
- Eslam Gomaa Ibrahim Ghoniem

## 📄 License

Add a license before publishing (for example MIT).
