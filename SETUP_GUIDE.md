# Setup Guide - Online Polling & Voting System

## Prerequisites

1. **Node.js** (v14 or higher) - [Download here](https://nodejs.org/)
2. **MongoDB** - [Download here](https://www.mongodb.com/try/download/community)
3. **npm** (comes with Node.js)

## Step-by-Step Setup

### 1. Install MongoDB

- Download and install MongoDB Community Edition
- Make sure MongoDB service is running:
  - **Windows**: MongoDB should start automatically as a service
  - **Mac/Linux**: Run `mongod` in terminal or start MongoDB service

### 2. Install Backend Dependencies

```bash
cd backend
npm install
```

### 3. Install Frontend Dependencies

```bash
cd backend/client
npm install
```

### 4. Start MongoDB

Make sure MongoDB is running on `mongodb://127.0.0.1:27017`

**Check if MongoDB is running:**
- Open MongoDB Compass and connect to `mongodb://127.0.0.1:27017`
- Or check if the service is running in Task Manager (Windows) / Activity Monitor (Mac)

### 5. Start the Backend Server

Open a terminal and run:

```bash
cd backend
npm start
```

You should see: `Server running on http://localhost:5000`
And: `Connected to MongoDB`

### 6. Start the Frontend Server

Open a **NEW** terminal window and run:

```bash
cd backend/client
npm start
```

The frontend will automatically open in your browser at `http://localhost:3000`

## Troubleshooting "Failed to Fetch" Error

If you see "Failed to fetch" when creating a survey or voting:

### ✅ Check 1: Is the backend server running?
- Look for `Server running on http://localhost:5000` in the backend terminal
- If not running, start it with `cd backend && npm start`

### ✅ Check 2: Is MongoDB running?
- Check Task Manager (Windows) or Activity Monitor (Mac) for MongoDB process
- Try connecting with MongoDB Compass: `mongodb://127.0.0.1:27017`
- If not running, start MongoDB service

### ✅ Check 3: Are both servers running?
- Backend should be on port **5000**
- Frontend should be on port **3000**
- Check with: `netstat -ano | findstr ":5000 :3000"` (Windows) or `lsof -i :5000 -i :3000` (Mac/Linux)

### ✅ Check 4: Browser Console Errors
- Open browser DevTools (F12)
- Check the Console tab for error messages
- Check the Network tab to see if API requests are failing

### ✅ Check 5: Firewall/Antivirus
- Make sure your firewall/antivirus isn't blocking Node.js or MongoDB
- Try temporarily disabling to test

## Common Issues

### MongoDB Connection Error
```
Mongo connection error: ...
```
**Solution:** Make sure MongoDB is installed and running

### Port Already in Use
```
Error: listen EADDRINUSE: address already in use :::5000
```
**Solution:** 
- Find and kill the process using the port
- Windows: `netstat -ano | findstr :5000` then `taskkill /PID <pid> /F`
- Mac/Linux: `lsof -ti:5000 | xargs kill`

### Module Not Found
```
Cannot find module 'express'
```
**Solution:** Run `npm install` in the backend folder

## Environment Variables (Optional)

If you need to change the API URL, create a `.env` file in `backend/client`:

```
REACT_APP_API_URL=http://localhost:5000/api
```

## Project Structure

```
LPU/
├── backend/
│   ├── server.js          # Backend API server
│   ├── package.json       # Backend dependencies
│   └── client/            # Frontend React app
│       ├── src/
│       │   └── App.js     # Main React component
│       └── package.json   # Frontend dependencies
```

## Need Help?

1. Check that MongoDB is running
2. Check that both backend and frontend servers are running
3. Check browser console for errors
4. Make sure all dependencies are installed (`npm install` in both folders)

