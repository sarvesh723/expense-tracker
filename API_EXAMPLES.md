# API Examples & Testing Guide

Use these examples to test the API with tools like Postman, curl, or Thunder Client.

## 🔐 Authentication

### Register New User

**Request:**
```bash
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "email": "john@example.com",
    "password": "password123",
    "confirmPassword": "password123"
  }'
```

**Response:**
```json
{
  "success": true,
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "name": "John Doe",
    "email": "john@example.com"
  }
}
```

### Login

**Request:**
```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john@example.com",
    "password": "password123"
  }'
```

**Response:**
```json
{
  "success": true,
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "name": "John Doe",
    "email": "john@example.com",
    "monthlyBudget": 0
  }
}
```

### Get Current User

**Request:**
```bash
curl -X GET http://localhost:5000/api/auth/me \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

**Response:**
```json
{
  "success": true,
  "data": {
    "_id": "507f1f77bcf86cd799439011",
    "name": "John Doe",
    "email": "john@example.com",
    "monthlyBudget": 5000,
    "currency": "USD",
    "createdAt": "2024-01-01T10:00:00Z"
  }
}
```

### Update Profile

**Request:**
```bash
curl -X PUT http://localhost:5000/api/auth/update \
  -H "Authorization: Bearer YOUR_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Jane Doe",
    "monthlyBudget": 7500,
    "currency": "USD"
  }'
```

**Response:**
```json
{
  "success": true,
  "data": {
    "_id": "507f1f77bcf86cd799439011",
    "name": "Jane Doe",
    "email": "john@example.com",
    "monthlyBudget": 7500,
    "currency": "USD"
  }
}
```

---

## 💳 Transactions

### Create Transaction (Expense)

**Request:**
```bash
curl -X POST http://localhost:5000/api/transactions \
  -H "Authorization: Bearer YOUR_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "expense",
    "category": "Food",
    "amount": 45.50,
    "description": "Dinner at restaurant",
    "date": "2024-01-15",
    "paymentMethod": "credit_card"
  }'
```

**Response:**
```json
{
  "success": true,
  "data": {
    "_id": "507f1f77bcf86cd799439012",
    "user": "507f1f77bcf86cd799439011",
    "type": "expense",
    "category": "Food",
    "amount": 45.50,
    "description": "Dinner at restaurant",
    "date": "2024-01-15",
    "paymentMethod": "credit_card",
    "createdAt": "2024-01-15T20:30:00Z"
  }
}
```

### Create Transaction (Income)

**Request:**
```bash
curl -X POST http://localhost:5000/api/transactions \
  -H "Authorization: Bearer YOUR_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "income",
    "category": "Salary",
    "amount": 3000,
    "description": "Monthly salary",
    "date": "2024-01-01",
    "paymentMethod": "bank_transfer"
  }'
```

### Get All Transactions

**Simple Request:**
```bash
curl -X GET http://localhost:5000/api/transactions \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

**With Filters:**
```bash
curl -X GET "http://localhost:5000/api/transactions?type=expense&category=Food&page=1&limit=10" \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

**With Date Range:**
```bash
curl -X GET "http://localhost:5000/api/transactions?startDate=2024-01-01&endDate=2024-01-31" \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

**With Search:**
```bash
curl -X GET "http://localhost:5000/api/transactions?search=restaurant" \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

**Response:**
```json
{
  "success": true,
  "count": 5,
  "total": 45,
  "pages": 9,
  "data": [
    {
      "_id": "507f1f77bcf86cd799439012",
      "type": "expense",
      "category": "Food",
      "amount": 45.50,
      "description": "Dinner at restaurant",
      "date": "2024-01-15",
      "paymentMethod": "credit_card"
    }
  ]
}
```

### Get Single Transaction

**Request:**
```bash
curl -X GET http://localhost:5000/api/transactions/507f1f77bcf86cd799439012 \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

### Update Transaction

**Request:**
```bash
curl -X PUT http://localhost:5000/api/transactions/507f1f77bcf86cd799439012 \
  -H "Authorization: Bearer YOUR_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "amount": 50.00,
    "description": "Dinner at restaurant - updated"
  }'
```

### Delete Transaction

**Request:**
```bash
curl -X DELETE http://localhost:5000/api/transactions/507f1f77bcf86cd799439012 \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

**Response:**
```json
{
  "success": true,
  "message": "Transaction deleted"
}
```

### Get Transaction Statistics

**Request:**
```bash
curl -X GET "http://localhost:5000/api/transactions/stats/summary?startDate=2024-01-01&endDate=2024-01-31" \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

**Response:**
```json
{
  "success": true,
  "data": {
    "summary": [
      {
        "_id": "income",
        "total": 5000,
        "count": 2
      },
      {
        "_id": "expense",
        "total": 1200,
        "count": 20
      }
    ],
    "byCategory": [
      {
        "_id": "Food",
        "total": 300,
        "count": 8
      },
      {
        "_id": "Transport",
        "total": 200,
        "count": 5
      }
    ]
  }
}
```

---

## 💰 Budgets

### Create Budget

**Request:**
```bash
curl -X POST http://localhost:5000/api/budgets \
  -H "Authorization: Bearer YOUR_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "category": "Food",
    "amount": 500,
    "month": "2024-01"
  }'
```

**Response:**
```json
{
  "success": true,
  "data": {
    "_id": "507f1f77bcf86cd799439013",
    "user": "507f1f77bcf86cd799439011",
    "category": "Food",
    "amount": 500,
    "month": "2024-01",
    "spent": 0,
    "createdAt": "2024-01-01T10:00:00Z"
  }
}
```

### Get Budgets for Month

**Request:**
```bash
curl -X GET "http://localhost:5000/api/budgets?month=2024-01" \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "_id": "507f1f77bcf86cd799439013",
      "category": "Food",
      "amount": 500,
      "month": "2024-01",
      "spent": 250
    },
    {
      "_id": "507f1f77bcf86cd799439014",
      "category": "Transport",
      "amount": 300,
      "month": "2024-01",
      "spent": 150
    }
  ]
}
```

### Get Budget Summary (with spending comparison)

**Request:**
```bash
curl -X GET http://localhost:5000/api/budgets/summary/2024-01 \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "_id": "507f1f77bcf86cd799439013",
      "category": "Food",
      "amount": 500,
      "spent": 350,
      "remaining": 150,
      "percentage": "70.00",
      "month": "2024-01"
    },
    {
      "_id": "507f1f77bcf86cd799439014",
      "category": "Transport",
      "amount": 300,
      "spent": 280,
      "remaining": 20,
      "percentage": "93.33",
      "month": "2024-01"
    }
  ]
}
```

### Update Budget

**Request:**
```bash
curl -X POST http://localhost:5000/api/budgets \
  -H "Authorization: Bearer YOUR_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "category": "Food",
    "amount": 600,
    "month": "2024-01"
  }'
```

### Delete Budget

**Request:**
```bash
curl -X DELETE http://localhost:5000/api/budgets/507f1f77bcf86cd799439013 \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

**Response:**
```json
{
  "success": true,
  "message": "Budget deleted"
}
```

---

## 🧪 Testing with Postman

### 1. Create a New Collection
- Click "Create New" → "Collection"
- Name it "Expense Tracker"

### 2. Create Environment Variables
- Click "Manage Environments"
- Create a new environment "Local"
- Add variables:
  ```
  url: http://localhost:5000
  token: (leave empty, will be filled after login)
  ```

### 3. Add Requests
For each request, set:
- **URL**: `{{url}}/api/auth/login`
- **Headers**: Add `Authorization: Bearer {{token}}`

### 4. Save Token from Login
- In login response, right-click the token
- Select "Set as: token"

---

## 🔑 Getting Your Token

### Option 1: From Login Response
1. Send login request
2. Copy the token from response
3. Use in other requests as: `Authorization: Bearer <token>`

### Option 2: From Browser
1. Log in through the web interface
2. Open DevTools (F12)
3. Go to Application → Local Storage
4. Find `authToken`

---

## 📊 Useful API Query Examples

### Get Today's Expenses
```bash
curl -X GET "http://localhost:5000/api/transactions?type=expense&startDate=2024-01-15&endDate=2024-01-15" \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

### Get This Month's Transactions
```bash
curl -X GET "http://localhost:5000/api/transactions?startDate=2024-01-01&endDate=2024-01-31" \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

### Get All Food Expenses
```bash
curl -X GET "http://localhost:5000/api/transactions?category=Food&type=expense" \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

### Search for "Restaurant"
```bash
curl -X GET "http://localhost:5000/api/transactions?search=restaurant" \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

### Get Last 5 Income Transactions
```bash
curl -X GET "http://localhost:5000/api/transactions?type=income&limit=5" \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

---

## ⚠️ Common Errors & Solutions

### 401 Unauthorized
```json
{
  "success": false,
  "message": "Not authorized to access this route"
}
```
**Solution**: Check your token is valid and included in Authorization header

### 400 Bad Request
```json
{
  "success": false,
  "errors": [...]
}
```
**Solution**: Check your request body has all required fields

### 404 Not Found
```json
{
  "success": false,
  "message": "Transaction not found"
}
```
**Solution**: Check the ID is correct and belongs to your account

### 500 Server Error
```json
{
  "success": false,
  "message": "Internal server error"
}
```
**Solution**: Check server console for error details, restart server

---

## 💡 Tips

1. **Always include Authorization header** for protected routes
2. **Date format**: Use ISO format (YYYY-MM-DD)
3. **Amount format**: Use decimal (e.g., 45.50, not 45 dollars)
4. **Month format**: Use YYYY-MM (e.g., 2024-01)
5. **Test in Postman** before integrating into apps
6. **Save responses** as examples for future reference

Happy testing! 🚀
