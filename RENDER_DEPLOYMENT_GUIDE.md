# 🚀 Deploying AgriNeura Backend to Render.com

## Prerequisites
- GitHub account
- Render.com account (free tier available)
- Your backend code ready

## Step-by-Step Deployment

### 1️⃣ Push Backend to GitHub

1. **Create a new repository on GitHub:**
   - Go to https://github.com/new
   - Name it `agrineura-backend`
   - Make it public or private (your choice)
   - Don't initialize with README

2. **Push your backend folder to GitHub:**
   ```powershell
   cd "d:\ANDROID STUDIO\ML\backend"
   git init
   git add .
   git commit -m "Initial backend setup with ML models"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/agrineura-backend.git
   git push -u origin main
   ```

   **Important:** Also upload `yield_df.csv` to the repository!

### 2️⃣ Create Render Account

1. Go to https://render.com
2. Click "Get Started for Free"
3. Sign up with GitHub (recommended for easy deployment)

### 3️⃣ Deploy on Render

1. **Create New Web Service:**
   - Click "New +" → "Web Service"
   - Connect your GitHub repository `agrineura-backend`
   - Or use "Public Git repository" if you prefer

2. **Configure the Service:**
   - **Name:** `agrineura-backend` (or any name you prefer)
   - **Region:** Choose closest to your users
   - **Branch:** `main`
   - **Root Directory:** Leave empty (or specify if needed)
   - **Runtime:** Python 3
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `gunicorn app:app`

3. **Set Environment (Free Tier):**
   - Select "Free" instance type
   - Note: Free tier spins down after 15 mins of inactivity

4. **Advanced Settings (Optional):**
   - **Environment Variables:** None needed for now
   - **Auto-Deploy:** Enable (deploys on every push to main)

5. **Click "Create Web Service"**

### 4️⃣ Wait for Deployment

- Render will install dependencies and start your app
- This takes 2-5 minutes
- You'll see build logs in real-time
- Once deployed, you'll get a URL like: `https://agrineura-backend.onrender.com`

### 5️⃣ Verify Backend is Live

Test your API endpoints:
```
https://agrineura-backend.onrender.com/api/health
https://agrineura-backend.onrender.com/api/dataset-stats
```

You should see JSON responses confirming the backend is running!

---

## 🔗 Next Steps: Connect Frontend to Backend

Once your backend is deployed, you'll need to:

1. **Update `src/pages/Portal.jsx`:**
   ```javascript
   // Change this line:
   const API_URL = 'http://localhost:5000/api';
   
   // To this (use your actual Render URL):
   const API_URL = 'https://agrineura-backend.onrender.com/api';
   ```

2. **Rebuild frontend:**
   ```powershell
   cd "d:\ANDROID STUDIO\ML"
   npm run build
   ```

3. **Redeploy to Netlify:**
   - Drag & drop the new `dist` folder to Netlify
   - Or push to GitHub and let Netlify auto-deploy

---

## 💡 Important Notes

**Free Tier Limitations:**
- Backend sleeps after 15 minutes of inactivity
- First request after sleep takes 30-60 seconds (cold start)
- 750 hours/month free (enough for personal projects)

**Troubleshooting:**
- If build fails, check the logs in Render dashboard
- Ensure `yield_df.csv` is in your GitHub repo
- Make sure all dependencies are in `requirements.txt`

**Upgrading (Optional):**
- Paid plans ($7/month) keep backend always running
- No cold starts, better performance

---

## 📁 Files Created for Deployment

✅ `Procfile` - Tells Render how to start the app
✅ `runtime.txt` - Specifies Python version
✅ `requirements.txt` - Updated with gunicorn

Your backend is now ready to deploy! 🎉
