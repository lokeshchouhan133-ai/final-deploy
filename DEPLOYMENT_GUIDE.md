# 🚀 Complete Deployment Guide

This guide walks you through pushing your code to GitHub and deploying it live on Render — step by step, with screenshots described at each stage.

---

## PART 1 — Push to GitHub

### Step 1.1 — Install Git (if not installed)

**Windows:** Download from https://git-scm.com/download/win  
**Mac:** Run `brew install git`  
**Linux:** Run `sudo apt-get install git`

Verify: `git --version`

---

### Step 1.2 — Create a GitHub Account

Go to https://github.com and sign up (free).

---

### Step 1.3 — Create a New Repository

1. Click the **+** icon (top-right) → **New repository**
2. Set:
   - **Repository name:** `personal-finance-manager`
   - **Visibility:** Public ✅
   - **DO NOT** check "Add a README" (we already have one)
3. Click **Create repository**
4. Copy the URL shown — it looks like:
   ```
   https://github.com/YOUR_USERNAME/personal-finance-manager.git
   ```

---

### Step 1.4 — Push Your Code

Open your terminal, navigate to the project folder, and run:

```bash
# Navigate into the project
cd personal-finance-manager

# Initialize git
git init

# Add all files
git add .

# First commit
git commit -m "Initial commit: Personal Finance Manager API"

# Set branch to main
git branch -M main

# Add remote (replace YOUR_USERNAME)
git remote add origin https://github.com/YOUR_USERNAME/personal-finance-manager.git

# Push
git push -u origin main
```

You'll be prompted for your GitHub username and password.  
> ⚠️ GitHub no longer accepts passwords — use a **Personal Access Token** instead:
> 1. Go to GitHub → Settings → Developer Settings → Personal Access Tokens → Tokens (classic)
> 2. Click **Generate new token (classic)**
> 3. Select scope: `repo`
> 4. Copy the token and use it as your password when pushing

✅ **Done!** Your code is now on GitHub at:  
`https://github.com/YOUR_USERNAME/personal-finance-manager`

---

## PART 2 — Deploy on Render

### Step 2.1 — Create a Render Account

Go to https://render.com and sign up using your GitHub account (recommended — makes linking repos easier).

---

### Step 2.2 — Create a New Web Service

1. From the Render Dashboard, click **New +** → **Web Service**

2. Click **Connect a repository**

3. If you signed up with GitHub, your repos will appear. Click **Connect** next to `personal-finance-manager`.  
   If not, click **Connect account** first to link GitHub.

---

### Step 2.3 — Configure the Service

Fill in these settings:

| Field | Value |
|-------|-------|
| **Name** | `personal-finance-manager` |
| **Region** | Oregon (US West) or closest to you |
| **Branch** | `main` |
| **Runtime** | `Docker` |
| **Plan** | `Free` |

Leave everything else as default.

Click **Create Web Service**.

---

### Step 2.4 — Wait for Build

Render will now:
1. Clone your repo
2. Build the Docker image (runs `mvn package`)
3. Start the container

**First build takes ~5–8 minutes.**

You'll see a live build log. When you see:
```
Your service is live 🎉
```
...your API is deployed!

---

### Step 2.5 — Get Your Live URL

Your URL will be:
```
https://personal-finance-manager.onrender.com
```
(or similar — check the top of your Render service page)

Test it quickly:
```bash
curl https://personal-finance-manager.onrender.com/api/auth/login \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"username":"test@x.com","password":"wrong"}'
```
You should get a `401` response — that means the API is live!

---

## PART 3 — Run the Test Script

### Step 3.1 — Download the test script

Save `financial_manager_tests.sh` to your computer (provided separately).

### Step 3.2 — Make it executable

```bash
chmod +x financial_manager_tests.sh
```

### Step 3.3 — Run it against your live URL

```bash
bash financial_manager_tests.sh https://personal-finance-manager.onrender.com/api
```

> ⏳ **First run:** The free Render tier sleeps after inactivity. If the service was sleeping, the first few requests may time out or take 30–60 seconds. Just re-run the script.

### Expected output:
```
================================================
Base URL: https://personal-finance-manager.onrender.com/api
Total Tests Executed: 86
Tests Passed: 86
Tests Failed: 0
Success Rate: 100%
🎉 ALL TESTS PASSED! 🎉
================================================
```

Take a screenshot of this output for your submission.

---

## PART 4 — Submission

Email to **Fauzia Khan** with:

1. **GitHub Repository URL:**  
   `https://github.com/YOUR_USERNAME/personal-finance-manager`

2. **Live API URL:**  
   `https://personal-finance-manager.onrender.com/api`

3. **Screenshot** of the test script output showing 86/86 tests passed

---

## ❓ Troubleshooting

### Build fails on Render
- Check the build log for errors
- Make sure `Dockerfile` is in the root of the repo
- Ensure `pom.xml` is present

### Service keeps sleeping (free tier)
- Free Render services sleep after 15 min of no traffic
- Use https://uptimerobot.com (free) to ping your service every 5 minutes and keep it awake

### Tests fail — connection refused
- Service may be sleeping — wait 60 seconds and retry
- Check Render dashboard → your service → Logs tab

### `git push` asks for password
- Use a GitHub Personal Access Token, not your account password
- Generate at: GitHub → Settings → Developer Settings → Personal Access Tokens

