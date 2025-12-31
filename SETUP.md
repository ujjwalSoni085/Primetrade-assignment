# Quick Setup Guide

## Step 1: Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file in the `backend` directory:
```
PORT=5000
MONGODB_URI=mongodb://localhost:27017/primetrade
JWT_SECRET=your_super_secret_jwt_key_change_this_in_production
JWT_EXPIRE=7d
```

Start MongoDB (if running locally) or use MongoDB Atlas connection string.

Start the backend:
```bash
npm start
```

## Step 2: Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

## Step 3: Access the Application

- Frontend: http://localhost:3000
- Backend API: http://localhost:5000

## Testing with Postman

1. Import `postman_collection.json` into Postman
2. Start with "Register" or "Login" request
3. Token will be automatically saved to collection variable
4. All other requests will use the token automatically

## Troubleshooting

### MongoDB Connection Error
- Ensure MongoDB is running locally, OR
- Update `MONGODB_URI` in `.env` with your MongoDB Atlas connection string

### Port Already in Use
- Change `PORT` in backend `.env` file
- Update frontend `vite.config.js` proxy target if needed

### CORS Errors
- Ensure backend is running before frontend
- Check that backend CORS is configured correctly

