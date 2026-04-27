# ⚙️ Setup Guide — Food Agent

## Step 1: Create GitHub Repo
1. Go to [github.com/new](https://github.com/new)
2. Name it: `food-agent`
3. Set to **Public** or **Private**
4. Click **Create repository**

## Step 2: Clone & Push These Files
```bash
git clone https://github.com/YOUR_USERNAME/food-agent.git
cd food-agent

# Copy the files into this folder, then:
git add .
git commit -m "🍔 Initial commit - Food Agent n8n workflow"
git push origin main
```

## Step 3: Import Workflow in n8n
1. Open n8n → Workflows → **Import from file**
2. Upload `workflow/food-agent-workflow.json`
3. Re-connect your credentials (OpenAI + Google Sheets)
4. Update the Google Sheet document IDs
5. Click **Publish**

## Step 4: Connect Lovable Frontend to GitHub
1. Open your project at [lovable.app](https://lovable.app)
2. Go to **Settings** (top right)
3. Click **Connect to GitHub**
4. Select your `food-agent` repo
5. Choose folder: `/frontend` (or root)
6. Click **Push** — Lovable will sync the frontend code

## Step 5: Update Webhook URL in Frontend
In your Lovable project, find the webhook URL setting and update it to:
```
https://YOUR_N8N_INSTANCE/webhook/foodagent
```

---

## 🔄 Keeping It Updated

### When you change the n8n workflow:
1. In n8n → `⋯` menu → **Download** → saves new JSON
2. Replace `workflow/food-agent-workflow.json`
3. `git add . && git commit -m "Update workflow" && git push`

### When you change the frontend:
- Lovable auto-syncs to GitHub if connected
- Or manually export and push to `/frontend` folder
