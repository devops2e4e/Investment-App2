# Deployment Guide - Finexa Investment App

This project consists of a React frontend and an Express backend.

## 🚀 Backend Deployment (Render)

You can deploy the backend using **Option A (Blueprint)** or **Option B (Manual)**.

### Option A: Use Render Blueprint (Recommended)
1. **GitHub**: Push your code to GitHub.
2. **Render**: Go to [Render Dashboard](https://dashboard.render.com/).
3. **Blueprints**: Click **New +** -> **Blueprint**.
4. **Connect**: Select your repository.
5. **Launch**: Render will automatically detect the `render.yaml` file and set up the `finexa-backend` service with one click.

### Option B: Manual Setup
1. **Create a new Web Service** on Render.
2. **Connect your GitHub repository**.
3. **Configure the service:**
    - **Name:** `finexa-backend` (or your choice)
    - **Root Directory:** `server`
    - **Environment:** `Node`
    - **Build Command:** `npm install`
    - **Start Command:** `npm start`
4. **Environment Variables:**
    - `SECRET_KEY`: Set this to a long random string.
    - `PORT`: (Render sets this automatically, but our code handles it).
5. **Note on Database:** This app uses **SQLite**. Render's free tier has an ephemeral filesystem, meaning your data will be reset every time the server sleeps or restarts. For persistent data on Render, you would need to:
    - Upgrade to a paid plan and use a **Render Disk**.
    - OR switch to a managed database like **Render PostgreSQL**.

## 🎨 Frontend Deployment (Vercel)

1. **GitHub**: Push your code to GitHub.
2. **Vercel**: Go to [Vercel Dashboard](https://vercel.com/dashboard).
3. **New Project**: Click **Add New** -> **Project**.
4. **Import**: Select your repository.
5. **Configure Project**:
    - **Framework Preset:** Vite (automatically detected)
    - **Build Command:** `npm run build`
    - **Output Directory:** `dist`
6. **Environment Variables**:
    - Expand the "Environment Variables" section.
    - Add **Key**: `VITE_API_URL`
    - Add **Value**: `https://investmentapi.e4eweb.space/api`
7. **Deploy**: Click **Deploy**.

## 🔗 Connecting the Two

Once your frontend is deployed on Vercel:
1. Copy the frontend URL provided by Vercel.
2. If you want to tighten security, update the `cors` settings in `server/index.js` to only allow your Vercel URL.
3. If you ever change your backend URL, update the `VITE_API_URL` in Vercel settings and re-deploy.

## 🔒 Security Notes
- **CORS:** The backend currently allows all origins (`app.use(cors())`). For production, it's safer to restrict this.
- **Environment Variables:** Always use Vercel's dashboard for secrets; never commit `.env` files.
