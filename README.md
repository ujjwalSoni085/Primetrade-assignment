# Primetrade Assignment - Full Stack Web Application

A scalable web application with authentication and task management dashboard, built with React.js frontend and Node.js/Express backend.

## Features

✅ **Frontend**
- React.js with Vite
- Responsive design using TailwindCSS
- Form validation (client-side)
- Protected routes (login required for dashboard)
- Modern UI/UX

✅ **Backend**
- Node.js/Express REST API
- JWT-based authentication
- MongoDB database
- Password hashing with bcrypt
- CRUD operations for tasks
- Profile management

✅ **Security**
- Password hashing (bcrypt)
- JWT authentication middleware
- Input validation (client & server)
- Error handling

## Project Structure

```
.
├── backend/
│   ├── models/          # MongoDB models (User, Task)
│   ├── routes/          # API routes (auth, profile, tasks)
│   ├── middleware/      # Auth middleware
│   ├── utils/           # Utility functions
│   └── server.js        # Express server
├── frontend/
│   ├── src/
│   │   ├── components/  # React components
│   │   ├── pages/       # Page components
│   │   ├── context/     # React context (Auth)
│   │   └── utils/       # API utilities
│   └── ...
├── API_DOCUMENTATION.md # API documentation
├── postman_collection.json # Postman collection
└── SCALING_NOTES.md     # Production scaling guide
```

## Setup Instructions

### Prerequisites
- Node.js (v18 or higher)
- MongoDB (local or MongoDB Atlas)
- npm or yarn

### Backend Setup

1. Navigate to backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Create `.env` file (copy from `.env.example`):
```bash
PORT=5000
MONGODB_URI=mongodb://localhost:27017/primetrade
JWT_SECRET=your_super_secret_jwt_key_change_this_in_production
JWT_EXPIRE=7d
```

4. Start MongoDB (if running locally):
```bash
# Make sure MongoDB is running on your system
```

5. Start the backend server:
```bash
npm start
# or for development with auto-reload:
npm run dev
```

The backend will run on `http://localhost:5000`

### Frontend Setup

1. Navigate to frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

The frontend will run on `http://localhost:3000`

## Usage

1. **Register a new account**: Navigate to `/register` and create an account
2. **Login**: Use your credentials at `/login`
3. **Dashboard**: After login, you'll be redirected to the dashboard
4. **Manage Tasks**: 
   - Create new tasks
   - Edit existing tasks
   - Delete tasks
   - Filter by status, priority, or search
5. **Update Profile**: Click on your name in the navbar to update profile

## API Endpoints

See `API_DOCUMENTATION.md` for complete API documentation.

### Quick Reference:
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/profile/me` - Get current user profile
- `PUT /api/profile/update` - Update profile
- `GET /api/tasks` - Get all tasks (with filters)
- `POST /api/tasks` - Create new task
- `PUT /api/tasks/:id` - Update task
- `DELETE /api/tasks/:id` - Delete task

## Postman Collection

Import `postman_collection.json` into Postman to test all API endpoints. The collection includes:
- Pre-configured requests for all endpoints
- Automatic token management (saves token after login/register)
- Example request bodies

## Testing

### Backend API Testing
Use the provided Postman collection or test endpoints directly:

```bash
# Health check
curl http://localhost:5000/api/health

# Register
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Test User","email":"test@example.com","password":"password123"}'
```

### Frontend Testing
The application includes client-side validation and error handling. Test the following:
- Form validation on login/register
- Protected route access
- Task CRUD operations
- Search and filter functionality

## Production Deployment

See `SCALING_NOTES.md` for detailed production scaling strategies including:
- Caching strategies
- Database optimization
- Security enhancements
- Deployment best practices
- Microservices architecture considerations

## Technologies Used

### Frontend
- React 18
- React Router DOM
- TailwindCSS
- Axios
- Vite

### Backend
- Node.js
- Express.js
- MongoDB (Mongoose)
- JWT (jsonwebtoken)
- bcryptjs
- express-validator
- CORS

## Security Features

- Password hashing with bcrypt (12 rounds)
- JWT token-based authentication
- Protected API routes with middleware
- Input validation on both client and server
- CORS configuration
- Error handling without exposing sensitive information

## License

This project is created for the Primetrade assignment.

