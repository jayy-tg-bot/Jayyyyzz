# 🚀 JAYYY Bot - Free 24/7 Hosting Guide

## 📋 What You Need
- A GitHub account (free)
- A Render account (free)
- Your Telegram Bot Token

---

## 🛠️ Step-by-Step Deployment

### Step 1: Create a GitHub Repository
1. Go to https://github.com
2. Click "New Repository"
3. Name it: `jayyy-telegram-bot`
4. Make it **Public**
5. Click "Create Repository"

### Step 2: Upload Your Bot Files
Upload these files to your GitHub repository:
- `Jayy.py` (your main bot file)
- `requirements.txt` (provided)
- `render.yaml` (provided)
- `Procfile` (provided)
- All your database `.txt` files (100082.txt, Amazon.txt, etc.)
- `user_access.json` (if you have existing users)
- `access_keys.json` (if you have existing keys)

### Step 3: Deploy to Render
1. Go to https://render.com
2. Sign up with your GitHub account
3. Click "New +" → "Web Service"
4. Connect your GitHub repository
5. Select your `jayyy-telegram-bot` repo
6. Render will auto-detect settings from `render.yaml`
7. Click "Create Web Service"

### Step 4: Done! ✅
Your bot will now run **24/7 for FREE**!

---

## 🔧 Important Notes

### Free Tier Limits:
- **Uptime**: 24/7 (never sleeps!)
- **Bandwidth**: 100GB/month
- **Build minutes**: 500 minutes/month
- **Disk**: Ephemeral (files reset on restart)

### For Database Files:
Since Render's free tier has ephemeral storage, your database files will reset when the service restarts. To fix this:

**Option 1**: Use Render Disk (paid) - Not recommended for free users

**Option 2**: Use an external database like:
- MongoDB Atlas (free tier available)
- Supabase (free tier available)
- PostgreSQL on Render (free tier available)

**Option 3**: Keep backups of your database files and re-upload when needed

---

## 🔄 Alternative Free Hosts

If Render doesn't work for you, try these:

### 1. Railway (https://railway.app)
- Free $5 credit monthly
- Easy deployment
- Good for bots

### 2. PythonAnywhere (https://pythonanywhere.com)
- Free tier available
- BUT requires daily keep-alive (visits every 24h)

### 3. Fly.io (https://fly.io)
- Free tier available
- Requires credit card (won't be charged)

---

## 🆘 Troubleshooting

### Bot not responding?
1. Check logs in Render dashboard
2. Make sure your bot token is correct
3. Verify all database files are uploaded

### Database files empty?
- This is normal on free tier restarts
- Keep backups and re-upload when needed

### Need help?
- Render Docs: https://render.com/docs
- Telegram Bot Docs: https://docs.python-telegram-bot.org/

---

## 💡 Pro Tips

1. **Backup your databases regularly** - Download your .txt files before making changes
2. **Monitor usage** - Check Render dashboard to stay within free limits
3. **Use webhooks instead of polling** (optional) - More efficient but harder to set up

---

🎉 **Your bot will be online 24/7 without running Termux!**
