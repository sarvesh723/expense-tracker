# 💰 Expense Tracker Website

A comprehensive web-based platform for managing personal finances. Track income and expenses, set budgets, categorize transactions, and view detailed financial reports using interactive charts.

## 📋 Table of Contents

- [Features](#features)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation & Setup](#installation--setup)
- [Configuration](#configuration)
- [Running the Application](#running-the-application)
- [API Documentation](#api-documentation)
- [Usage Guide](#usage-guide)
- [Features Details](#features-details)
- [Troubleshooting](#troubleshooting)

## ✨ Features

### User Management
- **User Registration and Login** - Secure authentication with JWT tokens
- **Profile Management** - Update name, email, and monthly budget
- **Session Persistence** - Tokens stored in browser local storage

### Financial Tracking
- **Add/Edit/Delete Expenses** - Full CRUD operations for transactions
- **Income Management** - Track multiple income sources
- **Transaction Categorization** - Organize transactions by custom categories
- **Payment Methods** - Support for multiple payment methods (cash, card, digital, etc.)

### Budget Management
- **Monthly Budget Setting** - Set spending limits per category per month
- **Budget Tracking** - Monitor spending against budgets with visual indicators
- **Budget Summary** - View remaining budget and spending percentages

### Reporting & Analytics
- **Expense Reports** - Comprehensive monthly financial summaries
- **Interactive Charts** - Visual representation of:
  - Expense distribution by category
  - Income vs Expense comparison
  - Budget vs Actual spending
- **Statistics** - Detailed statistics on income, expenses, and trends

### Search & Filter
- **Transaction Search** - Search by description or category
- **Advanced Filtering** - Filter by type, category, date range
- **Transaction History** - Complete transaction log with pagination

### Data & Security
- **Secure Storage** - MongoDB with password hashing using bcryptjs
- **JWT Authentication** - Stateless authentication for API
- **User Isolation** - Each user can only access their own data
- **Password Encryption** - Bcrypt hashing for secure password storage

## 🛠 Technology Stack

### Backend
- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB
- **Authentication**: JWT (JSON Web Tokens)
- **Password Hashing**: bcryptjs
- **Validation**: express-validator
- **CORS**: Enabled for cross-origin requests

### Frontend
- **HTML5** - Semantic markup
- **CSS3** - Modern styling with CSS Grid and Flexbox
- **JavaScript (Vanilla)** - No framework dependencies
- **Charts**: Chart.js for interactive visualizations
- **Responsive Design** - Mobile-first approach

### Development Tools
- **nodemon** - Auto-reload server during development
- **dotenv** - Environment variable management

## 📁 Project Structure

```
expense-tracker/
├── server/
│   ├── config/
│   │   └── db.js                    # MongoDB connection
│   ├── models/
│   │   ├── User.js                  # User schema
│   │   ├── Transaction.js           # Transaction schema
│   │   └── Budget.js                # Budget schema
│   ├── controllers/
│   │   ├── authController.js        # Auth logic
│   │   ├── transactionController.js # Transaction logic
│   │   └── budgetController.js      # Budget logic
│   ├── routes/
│   │   ├── auth.js                  # Auth routes
│   │   ├── transactions.js          # Transaction routes
│   │   └── budgets.js               # Budget routes
│   ├── middleware/
│   │   ├── auth.js                  # JWT verification
│   │   └── validation.js            # Input validation
│   └── app.js                       # Express app setup
│
├── public/
│   ├── index.html                   # Main HTML file
│   ├── css/
│   │   └── styles.css               # Styling
│   ├── js/
│   │   ├── api.js                   # API client
│   │   └── app.js                   # Frontend logic
│   └── assets/                      # Images, icons, etc.
│
├── package.json                     # Dependencies
├── .env                            # Environment variables
├── .gitignore                      # Git ignore rules
└── README.md                       # This file
```

## 📦 Prerequisites

Before you begin, ensure you have the following installed:

1. **Node.js** (v14 or higher)
   - Download from https://nodejs.org/
   - Verify installation: `node --version`

2. **npm** (comes with Node.js)
   - Verify installation: `npm --version`

3. **MongoDB** (v4.4 or higher)
   - **Option 1**: Local Installation
     - Download from https://www.mongodb.com/try/download/community
     - Follow installation guide for your OS
   - **Option 2**: MongoDB Atlas (Cloud)
     - Sign up at https://www.mongodb.com/cloud/atlas
     - Create a free cluster
     - Get connection string

4. **Git** (optional, for version control)
   - Download from https://git-scm.com/

## 🚀 Installation & Setup

### Step 1: Navigate to Project Directory

```bash
cd "path/to/expense tracker"
```

### Step 2: Install Backend Dependencies

```bash
npm install
```

This will install all required packages from `package.json`:
- express
- mongoose
- bcryptjs
- jsonwebtoken
- dotenv
- cors
- express-validator
- nodemon (dev dependency)

### Step 3: Set Up Environment Variables

Create or edit the `.env` file in the root directory:

```env
# MongoDB Connection String
MONGODB_URI=mongodb://localhost:27017/expense_tracker

# Server Configuration
PORT=5000
NODE_ENV=development

# JWT Secret (Change this in production!)
JWT_SECRET=your_super_secret_jwt_key_change_this_in_production

# JWT Expiration
JWT_EXPIRE=7d

# Server URL
SERVER_URL=http://localhost:5000
```

**Important**: 
- For local MongoDB: Use `mongodb://localhost:27017/expense_tracker`
- For MongoDB Atlas: Use your connection string from the atlas dashboard
- Change `JWT_SECRET` to a strong random string in production

### Step 4: MongoDB Setup

#### Option A: Local MongoDB

1. **Start MongoDB Server**
   - **Windows**: MongoDB should be running as a service. Check Services app.
   - **macOS**: `brew services start mongodb-community`
   - **Linux**: `sudo systemctl start mongod`

2. **Verify MongoDB is Running**
   ```bash
   mongo
   # or
   mongosh
   ```
   You should see a MongoDB shell prompt.

#### Option B: MongoDB Atlas (Cloud)

1. Create an account at https://www.mongodb.com/cloud/atlas
2. Create a new cluster
3. Get your connection string
4. Replace `MONGODB_URI` in `.env` with your connection string

## ⚙️ Configuration

### JWT Secret
The `.env` file contains `JWT_SECRET` which is used for signing authentication tokens. 

**For Development**: The default value is provided, but you can change it.

**For Production**: 
- Generate a strong random string: `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`
- Update the `JWT_SECRET` in your environment

### Database Configuration
The database name is `expense_tracker`. To use a different name:
1. Update `MONGODB_URI` in `.env`
2. Restart the server

### Port Configuration
Default port is 5000. To use a different port:
1. Update `PORT` in `.env`
2. Update `SERVER_URL` in `.env` to match
3. Restart the server

## 🏃 Running the Application

### Step 1: Start MongoDB (if using local)

```bash
# Windows
# Start MongoDB from Services or command line
mongod

# macOS
brew services start mongodb-community

# Linux
sudo systemctl start mongod
```

### Step 2: Start the Server

#### Option A: Development Mode (with auto-reload)

```bash
npm run dev
```

The server will start at http://localhost:5000 and automatically reload when you make changes to server files.

#### Option B: Production Mode

```bash
npm start
```

### Step 3: Access the Application

Open your browser and go to:
```
http://localhost:5000
```

You should see the Expense Tracker login page!

## 📚 API Documentation

### Base URL
```
http://localhost:5000/api
```

### Authentication Routes

#### Register User
```http
POST /api/auth/register
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "securepass123",
  "confirmPassword": "securepass123"
}

Response: { success: true, token: "jwt_token", user: {...} }
```

#### Login
```http
POST /api/auth/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "securepass123"
}

Response: { success: true, token: "jwt_token", user: {...} }
```

#### Get Current User
```http
GET /api/auth/me
Authorization: Bearer jwt_token

Response: { success: true, data: { ...user } }
```

#### Update Profile
```http
PUT /api/auth/update
Authorization: Bearer jwt_token
Content-Type: application/json

{
  "name": "Jane Doe",
  "monthlyBudget": 5000,
  "currency": "USD"
}

Response: { success: true, data: { ...updated_user } }
```

### Transaction Routes

#### Get All Transactions
```http
GET /api/transactions?type=expense&category=Food&startDate=2024-01-01
Authorization: Bearer jwt_token

Query Parameters:
- type: 'income' or 'expense'
- category: category name
- startDate: YYYY-MM-DD
- endDate: YYYY-MM-DD
- page: page number (default: 1)
- limit: items per page (default: 10)
- search: search term

Response: { success: true, count: 5, total: 50, pages: 10, data: [...] }
```

#### Create Transaction
```http
POST /api/transactions
Authorization: Bearer jwt_token
Content-Type: application/json

{
  "type": "expense",
  "category": "Food",
  "amount": 25.50,
  "description": "Lunch at restaurant",
  "date": "2024-01-15",
  "paymentMethod": "credit_card"
}

Response: { success: true, data: { ...transaction } }
```

#### Update Transaction
```http
PUT /api/transactions/:id
Authorization: Bearer jwt_token
Content-Type: application/json

{
  "amount": 30.00,
  "description": "Updated lunch"
}

Response: { success: true, data: { ...updated_transaction } }
```

#### Delete Transaction
```http
DELETE /api/transactions/:id
Authorization: Bearer jwt_token

Response: { success: true, message: "Transaction deleted" }
```

#### Get Statistics
```http
GET /api/transactions/stats/summary?startDate=2024-01-01&endDate=2024-01-31
Authorization: Bearer jwt_token

Response: {
  success: true,
  data: {
    summary: [
      { _id: "income", total: 5000, count: 2 },
      { _id: "expense", total: 1500, count: 15 }
    ],
    byCategory: [
      { _id: "Food", total: 500, count: 10 }
    ]
  }
}
```

### Budget Routes

#### Get Budgets
```http
GET /api/budgets?month=2024-01
Authorization: Bearer jwt_token

Response: { success: true, data: [...budgets] }
```

#### Create Budget
```http
POST /api/budgets
Authorization: Bearer jwt_token
Content-Type: application/json

{
  "category": "Food",
  "amount": 500,
  "month": "2024-01"
}

Response: { success: true, data: { ...budget } }
```

#### Delete Budget
```http
DELETE /api/budgets/:id
Authorization: Bearer jwt_token

Response: { success: true, message: "Budget deleted" }
```

#### Get Budget Summary
```http
GET /api/budgets/summary/2024-01
Authorization: Bearer jwt_token

Response: {
  success: true,
  data: [
    {
      category: "Food",
      amount: 500,
      spent: 350,
      remaining: 150,
      percentage: "70"
    }
  ]
}
```

## 💡 Usage Guide

### 1. Creating an Account
1. Go to http://localhost:5000
2. Click "Register" 
3. Enter your full name, email, and password
4. Click "Register" button
5. You'll be logged in automatically

### 2. Adding Transactions
1. Click "Transactions" in the navigation
2. Click "+ Add Transaction"
3. Fill in the form:
   - **Type**: Income or Expense
   - **Category**: Enter category (e.g., "Groceries", "Salary")
   - **Amount**: Enter the amount
   - **Description**: Optional, for notes
   - **Date**: Date of the transaction
   - **Payment Method**: How you paid
4. Click "Add Transaction"

### 3. Setting Budgets
1. Click "Budgets" in the navigation
2. Click "+ Add Budget"
3. Fill in the form:
   - **Category**: Which category to budget for
   - **Budget Amount**: Monthly limit for this category
   - **Month**: Which month this budget applies to
4. Click "Add Budget"
5. The budget card will show progress as you add expenses

### 4. Viewing Reports
1. Click "Reports" in the navigation
2. Select a month to analyze
3. Click "Generate Report"
4. View charts showing:
   - Expense distribution by category
   - Budget vs Actual spending

### 5. Managing Profile
1. Click "Profile" in the navigation
2. Update your:
   - **Full Name**
   - **Monthly Budget**: Overall monthly limit
   - **Currency**: Preferred currency (USD, EUR, etc.)
3. Click "Save Changes"

### 6. Dashboard Overview
The dashboard shows:
- **Total Income**: Sum of all income entries
- **Total Expenses**: Sum of all expense entries
- **Net Balance**: Income minus expenses
- **Monthly Budget**: Overall budget limit
- **Charts**: Visual breakdown of your spending
- **Recent Transactions**: Your latest 5 transactions

## 🔧 Features Details

### Categories
You can create custom categories. Some common examples:
- **Expenses**: Food, Transport, Utilities, Entertainment, Shopping, Healthcare
- **Income**: Salary, Freelance, Bonus, Investment, Gift

### Payment Methods
- Cash
- Credit Card
- Debit Card
- Bank Transfer
- Digital Wallet (PayPal, Google Pay, etc.)
- Other

### Budget Status Indicators
- **Green (OK)**: 0-70% of budget spent
- **Orange (Warning)**: 71-90% of budget spent
- **Red (Critical)**: 91-100% of budget spent

### Data Export
Currently, data is stored in MongoDB. To export:
1. Use MongoDB tools to export collections
2. Or implement API endpoints for CSV export

## 🐛 Troubleshooting

### Problem: MongoDB Connection Error

**Error**: `MongooseError: Cannot connect to MongoDB`

**Solutions**:
1. Check if MongoDB is running
   ```bash
   # Windows: Check Services
   # macOS: brew services list
   # Linux: sudo systemctl status mongod
   ```

2. Verify connection string in `.env`
   - Local: `mongodb://localhost:27017/expense_tracker`
   - Atlas: Check your connection string

3. If using MongoDB Atlas, whitelist your IP:
   - Go to Atlas dashboard → Network Access
   - Add your IP address to whitelist

### Problem: Port Already in Use

**Error**: `listen EADDRINUSE: address already in use :::5000`

**Solutions**:
1. Change port in `.env`: `PORT=5001`
2. Or kill the process using port 5000:
   ```bash
   # Windows
   netstat -ano | findstr :5000
   taskkill /PID <PID> /F

   # macOS/Linux
   lsof -i :5000
   kill -9 <PID>
   ```

### Problem: CORS Error

**Error**: `Access to XMLHttpRequest has been blocked by CORS policy`

**Solutions**:
1. Ensure server is running
2. Check `SERVER_URL` in `.env` matches your URL
3. CORS is enabled by default in `app.js`

### Problem: JWT Token Expired

**Error**: `Not authorized to access this route`

**Solutions**:
1. Log out and log back in
2. Check browser's Local Storage:
   - Open DevTools (F12)
   - Go to Application → Local Storage
   - Look for `authToken`

### Problem: MongoDB Data Loss

**Backup your data**:
```bash
# Export data
mongoexport --uri="mongodb://localhost:27017/expense_tracker" --collection=transactions --out=transactions.json

# Import data
mongoimport --uri="mongodb://localhost:27017/expense_tracker" --collection=transactions --file=transactions.json
```

### Problem: Frontend Not Loading

**Error**: Blank page or JS errors in console

**Solutions**:
1. Check if server is running: `npm run dev`
2. Open browser console (F12) and check for errors
3. Clear browser cache: Ctrl+Shift+Delete
4. Hard refresh: Ctrl+F5

### Problem: Slow Performance

**Solutions**:
1. Add database indexes (already included in schema)
2. Limit transaction fetching:
   - Use filters to reduce data
   - Check database size: `db.stats()`
3. Archive old transactions
4. Optimize MongoDB queries

## 📝 Example Workflows

### Workflow 1: Daily Expense Tracking
1. Log in each day
2. Go to Transactions
3. Add daily expenses as they happen
4. Check Dashboard for daily summary

### Workflow 2: Monthly Budget Planning
1. Go to Budgets
2. Set budget for each spending category
3. Throughout month, track expenses
4. Monitor progress with visual indicators
5. At month-end, review reports

### Workflow 3: Financial Analysis
1. Go to Reports
2. Select a month
3. Review expense distribution chart
4. Compare spending to budget
5. Identify areas to cut spending

## 🔒 Security Best Practices

1. **Change JWT_SECRET** in production
2. **Use HTTPS** when deploying to production
3. **Regular Backups** of MongoDB data
4. **Password Requirements** - Enforce strong passwords
5. **Rate Limiting** - Consider adding rate limiting for API
6. **Input Validation** - Always validate user input (already implemented)

## 📦 Deployment

### Deploy to Heroku (Free Tier)

1. Create Heroku account: https://www.heroku.com
2. Install Heroku CLI
3. Login: `heroku login`
4. Create app: `heroku create your-app-name`
5. Add MongoDB Atlas URL: `heroku config:set MONGODB_URI=your_atlas_url`
6. Deploy: `git push heroku main`

### Deploy to Other Platforms

- **AWS**: EC2 + RDS MongoDB
- **DigitalOcean**: Droplet + Managed MongoDB
- **Google Cloud**: Compute Engine + Cloud MongoDB
- **Azure**: App Service + Cosmos DB

## 📞 Support & Feedback

For issues or feature requests:
1. Check the Troubleshooting section
2. Review API documentation
3. Check MongoDB logs
4. Check browser console for errors

## 📄 License

This project is open source and available under the MIT License.

## 🎓 Learning Resources

- **Express.js**: https://expressjs.com/
- **MongoDB**: https://docs.mongodb.com/
- **JWT**: https://jwt.io/
- **Chart.js**: https://www.chartjs.org/
- **CSS Grid**: https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Grid_Layout
- **Fetch API**: https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API

---

**Happy tracking! Start managing your finances effectively today! 💰**
