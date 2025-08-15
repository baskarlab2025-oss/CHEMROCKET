# Open Chemistry Platform

## Deployment Guide

### 1. Backend (Render)
1. Go to https://render.com
2. Create a new **Web Service**
3. Connect your GitHub repository
4. Select the branch with this project
5. In the settings:
   - **Root Directory:** `backend`
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `python main.py`
6. Deploy

### 2. Frontend (Netlify)
1. Go to https://netlify.com
2. Click **Add New Site** > **Import from Git**
3. Select the same GitHub repository
4. In the settings:
   - **Root Directory:** `frontend`
   - **Build Command:** `npm install && npm run build`
   - **Publish Directory:** `dist`
5. Deploy

---
**Note:** Make sure you push both `backend/` and `frontend/` to the same repository.
