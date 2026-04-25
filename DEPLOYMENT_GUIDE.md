# Deployment & Submission Guide

## Step 1: Setup MongoDB Atlas (Free)

1. Go to https://www.mongodb.com/cloud/atlas
2. Sign up or log in
3. Create a new project
4. Click "Build a Deployment" → Select M0 (Free tier)
5. Choose cloud provider (AWS, Google Cloud, or Azure)
6. In Security, create a Database User:
   - Username: `mern_user`
   - Password: Generate secure password
7. Add IP Address: Click "Allow Access from Anywhere" (0.0.0.0/0) for development
8. Complete the setup and click "Connect"
9. Choose "Drivers" → Node.js
10. Copy the connection string (it looks like):
    ```
    mongodb+srv://mern_user:<password>@cluster0.xxxxx.mongodb.net/?retryWrites=true&w=majority
    ```
11. Replace `<password>` with your actual password
12. In the URL, change the database name to `item_manager`:
    ```
    mongodb+srv://mern_user:<password>@cluster0.xxxxx.mongodb.net/item_manager?retryWrites=true&w=majority
    ```

## Step 2: Update Backend .env

Edit `backend/.env` and paste your MongoDB URI:
```
MONGO_URI=mongodb+srv://mern_user:YOUR_PASSWORD@cluster0.xxxxx.mongodb.net/item_manager?retryWrites=true&w=majority
PORT=5000
```

## Step 3: Test Locally First

Run both backend and frontend locally:
```bash
# Terminal 1 - Backend
cd backend
npm install
npm start

# Terminal 2 - Frontend
cd frontend
npm install
npm run dev
```

Test the app locally at `http://localhost:5173` (or the Vite URL shown)

---

## Step 4: Deploy Backend to Render

1. Go to https://render.com
2. Sign up with GitHub
3. Click "New +" → "Web Service"
4. Connect your GitHub repository
5. Fill in deployment settings:
   - **Name:** item-manager-api
   - **Environment:** Node
   - **Build Command:** `cd backend && npm install`
   - **Start Command:** `cd backend && npm start`
   - **Instance Type:** Free

6. Add Environment Variable:
   - **MONGO_URI:** Paste your MongoDB connection string
   - **NODE_ENV:** production

7. Deploy! (takes ~2-3 minutes)
8. Copy your Render URL (e.g., `https://item-manager-api.onrender.com`)

---

## Step 5: Update Frontend for Deployed Backend

1. Update `frontend/src/App.jsx`:
   - Change `http://localhost:5000/api/items` to your Render URL
   - Example: `https://item-manager-api.onrender.com/api/items`

2. Update both occurrences in `fetchItems()` and `handleSubmit()` functions

3. Update the `handleDelete()` function similarly

---

## Step 6: Deploy Frontend to Vercel

1. Go to https://vercel.com
2. Sign up with GitHub
3. Click "New Project" → Select your repository
4. Framework Preset: Vite
5. Build settings:
   - **Build Command:** `cd frontend && npm run build`
   - **Output Directory:** `frontend/dist`
   - **Install Command:** `npm install`

6. Deploy!
7. Copy your Vercel URL (e.g., `https://item-manager-frontend.vercel.app`)

---

## Step 7: Enable CORS on Backend

Update your `backend/server.js` to allow your Vercel frontend URL:

```javascript
app.use(cors({
  origin: 'https://item-manager-frontend.vercel.app', // Replace with your Vercel URL
  credentials: true
}));
```

Redeploy backend after this change.

---

## Step 8: Create SUBMISSION.md

Create a file called `SUBMISSION.md` in your repository root with:

```markdown
# MERN Stack Item Manager - Submission

## Deployment Links

- **Frontend URL:** https://item-manager-frontend.vercel.app
- **Backend API URL:** https://item-manager-api.onrender.com

## Features Implemented

✅ Added `description` and `category` fields to Item model
✅ Updated frontend form with new input fields
✅ Implemented DELETE functionality
✅ Deployed both frontend and backend

## Screenshots

### Screenshot 1: Working UI with New Fields
[Add screenshot here showing items with description and category]

### Screenshot 2: MongoDB Data
[Add screenshot from MongoDB Atlas showing the item_manager database with items]

### Screenshot 3: Deployment Verification
[Add screenshot from Render/Vercel dashboard showing "Live" or "Success" status]
```

---

## Testing the Deployed App

1. Visit your Vercel frontend URL
2. Try adding an item with all fields (name, price, description, category)
3. Verify it appears in the list
4. Try deleting an item
5. Check MongoDB Atlas to confirm data persistence

---

## Troubleshooting

**CORS Error?**
- Update backend `server.js` with your Vercel URL
- Redeploy backend

**502 Bad Gateway on Render?**
- Wait 2-3 minutes for cold start
- Check Render logs for errors
- Verify MONGO_URI is correct

**Frontend can't reach backend?**
- Check you updated the API URL correctly
- Verify backend is working at deployed URL
- Check CORS settings

---

Need help with any step? Let me know!
