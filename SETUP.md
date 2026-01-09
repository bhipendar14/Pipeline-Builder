# 🚀 Setup Instructions - VectorShift Pipeline Builder

Simple step-by-step guide to run this project on your machine.

---

## ⚡ Quick Setup (5 minutes)

### Prerequisites
Make sure you have installed:
- **Node.js** (version 14 or higher) - [Download here](https://nodejs.org/)
- **Python** (version 3.8 or higher) - [Download here](https://www.python.org/)

---

## 📝 Step-by-Step Instructions

### **Step 1: Download the Project**
```bash
# If you have the zip file, extract it
# Or clone from GitHub:
git clone <repository-url>
cd Assignment
```

---

### **Step 2: Setup Backend (Python)**

```bash
# Navigate to backend folder
cd backend

# Install Python dependencies
pip install -r requirements.txt

# Start the backend server
python -m uvicorn main:app --reload
```

**✅ Backend is ready!** You should see:
```
INFO:     Uvicorn running on http://127.0.0.1:8000
```

**Keep this terminal window open!**

---

### **Step 3: Setup Frontend (React)**

**Open a NEW terminal window**, then:

```bash
# Navigate to frontend folder (from project root)
cd frontend

# Install Node.js dependencies (this may take 2-3 minutes)
npm install

# Start the frontend application
npm start
```

**✅ Frontend is ready!** Your browser will automatically open to:
```
http://localhost:3000
```

**Keep this terminal window open too!**

---

## 🎉 You're Done!

You should now see:
- **Backend running** at: http://localhost:8000
- **Frontend running** at: http://localhost:3000

The application will automatically open in your browser!

---

## 🎮 How to Use

1. **Drag nodes** from the toolbar onto the canvas
2. **Click on nodes** to edit their settings (model selection, temperature, etc.)
3. **Connect nodes** by dragging from the right side (output) to the left side (input)
4. **Delete nodes** by clicking the ❌ button in the top-right corner of any node
5. **Analyze your pipeline** by clicking the "Analyze Pipeline" button at the bottom

---

## ❌ Troubleshooting

### Problem: Backend won't start

**Error: `ModuleNotFoundError`**
```bash
# Solution: Install dependencies again
cd backend
pip install --upgrade pip
pip install -r requirements.txt
```

**Error: `Port 8000 already in use`**
```bash
# Solution: Kill the process or use a different port
python -m uvicorn main:app --reload --port 8001
```

---

### Problem: Frontend won't start

**Error: `npm: command not found`**
- **Solution**: Install Node.js from https://nodejs.org/

**Error: `Port 3000 already in use`**
- **Solution**: Kill the process using port 3000, or the app will offer to use port 3001

**Error: Dependencies not installing**
```bash
# Solution: Clean install
cd frontend
rm -rf node_modules package-lock.json
npm install
```

---

### Problem: Nodes won't connect

**Solution**: Make sure BOTH servers are running:
1. Check terminal 1: Backend should show "Uvicorn running"
2. Check terminal 2: Frontend should show "webpack compiled"
3. Refresh your browser (Ctrl+R or Cmd+R)

---

## 🛑 To Stop the Servers

In each terminal window, press:
- **Windows**: `Ctrl + C`
- **Mac/Linux**: `Cmd + C` or `Ctrl + C`

---

## 📁 What's Included

```
Assignment/
├── frontend/          # React application
│   ├── src/           # Source code
│   └── package.json   # Node dependencies
├── backend/           # FastAPI server  
│   ├── main.py        # Backend logic
│   └── requirements.txt  # Python dependencies
└── README.md          # Full documentation
```

---

## 💡 Tips

- **Don't close the terminal windows** while using the app
- **Both servers must be running** for full functionality
- **First time installation** takes longer (downloading dependencies)
- **Subsequent starts** are much faster

---

## 🎯 Quick Commands Reference

**Backend:**
```bash
cd backend
pip install -r requirements.txt    # First time only
python -m uvicorn main:app --reload  # Every time
```

**Frontend:**
```bash
cd frontend
npm install          # First time only
npm start            # Every time
```

---

## 📞 Need Help?

If something doesn't work:
1. Make sure you have the latest Node.js and Python installed
2. Check the Troubleshooting section above
3. Make sure no other applications are using ports 3000 or 8000

---

**🎉 Enjoy building pipelines!**
