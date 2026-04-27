# 🍔 Food Agent — n8n AI Workflow

A smart restaurant assistant powered by **n8n**, **OpenAI**, and **Google Sheets**.  
Frontend built with [Lovable.app](https://lovable.app).

---

## 🧠 What It Does

- Answers customer FAQs from a Google Sheet
- Shows the food menu with prices
- Takes orders step-by-step (name → items → quantity)
- Calculates total price automatically
- Saves confirmed orders to Google Sheets
- Remembers conversation context per session (memory buffer)

---

## 🏗️ Architecture

```
Frontend (Lovable)
      │
      │  POST /webhook/foodagent
      ▼
  n8n Webhook
      │
      ▼
  AI Agent (OpenAI GPT)
  ├── 🧠 Simple Memory (session-based)
  ├── 📋 Google Sheets Tool → ORDER LIST (read)
  ├── ❓ Google Sheets Tool → FAQ (read)
  └── ✍️  Google Sheets Tool → SAVE DATA OF ORDER (append)
      │
      ▼
  Respond to Webhook → back to Frontend
```

---

## 📁 Project Structure

```
food-agent/
├── README.md
├── workflow/
│   └── food-agent-workflow.json   ← Import this into n8n
├── docs/
│   └── setup.md                   ← Step-by-step setup guide
└── .gitignore
```

---

## 🚀 Quick Start

### 1. Import Workflow into n8n
1. Open your n8n instance
2. Go to **Workflows** → **Import from file**
3. Select `workflow/food-agent-workflow.json`

### 2. Set Up Google Sheets
Create a Google Sheet named `resturantt` with 3 tabs:
- **ORDER LIST** — your menu items (name, price, category, availability)
- **FAQ** — question & answer columns
- **SAVE DATA OF ORDER** — columns: `order_id`, `customer_name`, `phone`, `items`, `total_amount`, `status`, `order_time`

### 3. Connect Credentials
- Add your **OpenAI API key** in n8n credentials
- Add your **Google Sheets OAuth2** credentials in n8n

### 4. Update Sheet IDs
Replace `YOUR_GOOGLE_SHEET_ID` in the workflow with your actual Google Sheet ID  
(found in the sheet URL: `docs.google.com/spreadsheets/d/YOUR_ID_HERE/edit`)

### 5. Activate Webhook
- Click **Publish** in n8n to activate the webhook
- Webhook URL: `https://YOUR_N8N_INSTANCE/webhook/foodagent`

### 6. Connect Frontend
- In your Lovable project, update the webhook URL to point to your n8n instance

---

## 🔐 Security Notes

- ✅ Never commit real API keys or credentials
- ✅ Google Sheet IDs in the workflow are placeholders
- ✅ Credential IDs are removed from this public version
- ❌ Do not share your n8n instance URL publicly

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Workflow Automation | n8n |
| AI Model | OpenAI GPT (gpt-5-mini) |
| Database | Google Sheets |
| Frontend | Lovable.app |
| Memory | n8n Buffer Window Memory |

---

## 📞 Webhook API

**Endpoint:** `POST /webhook/foodagent`

**Request Body:**
```json
{
  "message": "I want to order a burger"
}
```

**Response:**
```json
{
  "output": "Sure! I'd love to help you order. Could I get your name please?"
}
```

---

## 📄 License

MIT — free to use and modify.
