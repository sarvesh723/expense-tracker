# 🚀 Quick Start Guide

Get your Expense Tracker running in 5 minutes!

## ⚡ Quick Setup (5 Minutes)

### 1. Open Terminal/Command Prompt in Project Folder

```bash
cd "path/to/expense tracker"
```

### 2. Install Dependencies (2 minutes)

```bash
npm install
```

### 3. Start MongoDB

**Choose one:**

- **Windows**: Open MongoDB Compass or ensure mongod service is running
- **macOS**: `brew services start mongodb-community`
- **Linux**: `sudo systemctl start mongod`

### 4. Start the Server

```bash
npm run dev
```

You'll see:
```
MongoDB Connected: localhost:27017
Server running on port 5000
```

### 5. Open in Browser

Go to: **http://localhost:5000**

✅ **Done!** You're ready to use the app!

---

## 📝 First Steps

### Create Your Account
1. Click "Register"
2. Enter name, email, password
3. Click "Register"

### Add Your First Transaction
1. Click "Transactions"
2. Click "+ Add Transaction"
3. Fill in details:
   - Type: Expense
   - Category: Groceries
   - Amount: 50
   - Description: Weekly groceries
4. Click "Add Transaction"

### Set a Budget
1. Click "Budgets"
2. Click "+ Add Budget"
3. Fill in:
   - Category: Groceries
   - Amount: 200
   - Month: (current month)
4. Click "Add Budget"

### View Your Dashboard
1. Click "Dashboard"
2. See your summary and charts!

---

## 🔧 Common Commands

```bash
# Development (auto-reload)
npm run dev

# Production
npm start

# Install dependencies
npm install

# Add a new package
npm install package-name
```

---

## 🆘 Troubleshooting

**Issue**: `Cannot connect to MongoDB`
- Start MongoDB service
- Check MONGODB_URI in .env

**Issue**: `Port 5000 already in use`
- Change PORT in .env to 5001
- Or kill the process: `taskkill /PID <PID> /F` (Windows)

**Issue**: `Blank page on load`
- Make sure server is running
- Open DevTools (F12) to check console errors
- Clear cache and refresh: Ctrl+F5

---

## 📚 What's Next?

- Read [README.md](./README.md) for detailed documentation
- Check [API_EXAMPLES.md](./API_EXAMPLES.md) for API usage
- Explore the code structure in each folder

Happy tracking! 💰
