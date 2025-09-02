# Task Manager - MERN Stack Application

A full-stack task management application built with the MERN stack (MongoDB, Express.js, React, Node.js) featuring Firebase Authentication and role-based authorization.

## 🚀 Features

### Authentication & Authorization
- **Firebase Authentication** for secure user registration and login
- **Role-based authorization** with admin and user roles
- **Protected routes** based on user roles
- **JWT token management** for secure API access

### Task Management
- **CRUD Operations** for tasks (Create, Read, Update, Delete)
- **Role-based access control** for task operations
- **Task filtering** by status, priority, and search
- **Task assignment** to different users
- **Due date tracking** with overdue indicators
- **Tag system** for task categorization

### User Management (Admin Only)
- **User role management** (promote/demote users)
- **User statistics** and overview
- **User search and filtering**

### Dashboard
- **Task statistics** overview
- **Recent tasks** display
- **Role-based data** (users see their tasks, admins see all)

## 🛠️ Tech Stack

### Backend
- **Node.js** with Express.js framework
- **MongoDB** with Mongoose ODM
- **Firebase Admin SDK** for authentication
- **Helmet** for security headers
- **CORS** for cross-origin requests
- **Rate limiting** for API protection

### Frontend
- **React 18** with functional components and hooks
- **React Router** for client-side routing
- **Firebase SDK** for authentication
- **Axios** for API calls
- **React Toastify** for notifications
- **Tailwind CSS** for styling

## 📋 Prerequisites

Before running this application, make sure you have the following installed:

- **Node.js** (v16 or higher)
- **MongoDB** (local installation or MongoDB Atlas)
- **Firebase Project** with Authentication enabled

## 🔧 Installation & Setup

### 1. Clone the Repository

```bash
git clone <repository-url>
cd mern-task-manager
```

### 2. Install Dependencies

```bash
# Install root dependencies
npm install

# Install all dependencies (backend + frontend)
npm run install-all
```

### 3. Environment Configuration

#### Backend Environment Variables

Create a `.env` file in the `backend` directory:

```bash
cp backend/env.example backend/.env
```

Update the following variables in `backend/.env`:

```env
# Server Configuration
PORT=5000
NODE_ENV=development

# MongoDB Configuration
MONGODB_URI=mongodb://localhost:27017/taskmanager

# Frontend URL (for CORS)
FRONTEND_URL=http://localhost:3000

# Firebase Admin SDK Configuration
FIREBASE_PROJECT_ID=your-firebase-project-id
FIREBASE_CLIENT_EMAIL=your-firebase-client-email
FIREBASE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\nYour Firebase Private Key Here\n-----END PRIVATE KEY-----"
```

#### Frontend Environment Variables

Create a `.env` file in the `frontend` directory:

```bash
cp frontend/env.example frontend/.env
```

Update the following variables in `frontend/.env`:

```env
# Firebase Configuration
REACT_APP_FIREBASE_API_KEY=your-firebase-api-key
REACT_APP_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
REACT_APP_FIREBASE_PROJECT_ID=your-firebase-project-id
REACT_APP_FIREBASE_STORAGE_BUCKET=your-project.appspot.com
REACT_APP_FIREBASE_MESSAGING_SENDER_ID=your-messaging-sender-id
REACT_APP_FIREBASE_APP_ID=your-firebase-app-id

# Backend API URL
REACT_APP_API_URL=http://localhost:5000/api
```

### 4. Firebase Setup

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Create a new project or use an existing one
3. Enable Authentication with Email/Password provider
4. Generate a service account key:
   - Go to Project Settings > Service Accounts
   - Click "Generate new private key"
   - Download the JSON file
   - Extract the values for your backend `.env` file
5. Get your web app configuration:
   - Go to Project Settings > General
   - Scroll down to "Your apps" section
   - Click on the web app icon or add a new web app
   - Copy the configuration values to your frontend `.env` file

### 5. MongoDB Setup

#### Option 1: Local MongoDB
1. Install MongoDB locally
2. Start MongoDB service
3. The application will create the database automatically

#### Option 2: MongoDB Atlas
1. Create a MongoDB Atlas account
2. Create a new cluster
3. Get your connection string
4. Update `MONGODB_URI` in your backend `.env` file

## 🚀 Running the Application

### Development Mode

Run both backend and frontend concurrently:

```bash
npm run dev
```

This will start:
- Backend server on `http://localhost:5000`
- Frontend development server on `http://localhost:3000`

### Individual Services

#### Backend Only
```bash
npm run server
```

#### Frontend Only
```bash
npm run client
```

### Production Mode

#### Backend
```bash
cd backend
npm start
```

#### Frontend
```bash
cd frontend
npm run build
# Serve the build folder with a static server
```

## 📚 API Documentation

### Authentication Endpoints

#### Get User Profile
```
GET /api/auth/profile
Authorization: Bearer <firebase-token>
```

#### Update User Profile
```
PUT /api/auth/profile
Authorization: Bearer <firebase-token>
Content-Type: application/json

{
  "name": "Updated Name"
}
```

#### Get All Users (Admin Only)
```
GET /api/auth/users?page=1&limit=10&role=user&search=john
Authorization: Bearer <firebase-token>
```

#### Update User Role (Admin Only)
```
PUT /api/auth/users/:userId/role
Authorization: Bearer <firebase-token>
Content-Type: application/json

{
  "role": "admin"
}
```

### Task Endpoints

#### Create Task
```
POST /api/tasks
Authorization: Bearer <firebase-token>
Content-Type: application/json

{
  "title": "Task Title",
  "description": "Task Description",
  "priority": "high",
  "assignedTo": "user-id",
  "dueDate": "2024-01-15",
  "tags": ["urgent", "frontend"]
}
```

#### Get All Tasks
```
GET /api/tasks?page=1&limit=10&status=pending&priority=high&search=task
Authorization: Bearer <firebase-token>
```

#### Get Specific Task
```
GET /api/tasks/:taskId
Authorization: Bearer <firebase-token>
```

#### Update Task
```
PUT /api/tasks/:taskId
Authorization: Bearer <firebase-token>
Content-Type: application/json

{
  "title": "Updated Title",
  "status": "completed",
  "priority": "medium"
}
```

#### Delete Task
```
DELETE /api/tasks/:taskId
Authorization: Bearer <firebase-token>
```

#### Get Task Statistics (Admin Only)
```
GET /api/tasks/stats/summary
Authorization: Bearer <firebase-token>
```

### Health Check
```
GET /api/health
```

## 🔐 Role-Based Access Control

### User Roles

#### Regular User (`user`)
- Can create, read, update, and delete their own tasks
- Can view tasks assigned to them
- Cannot access admin panel
- Cannot manage other users

#### Admin (`admin`)
- Can perform all user operations
- Can view and manage all tasks in the system
- Can access admin panel
- Can manage user roles
- Can view system statistics

### Access Control Rules

1. **Task Creation**: Users can create tasks and assign them to any user
2. **Task Reading**: Users can only see tasks assigned to them or created by them
3. **Task Updates**: Users can update tasks assigned to them or created by them
4. **Task Deletion**: Only task creators and admins can delete tasks
5. **User Management**: Only admins can manage user roles

## 🎨 User Interface

### Pages

1. **Login/Signup**: Authentication pages with form validation
2. **Dashboard**: Overview with statistics and recent tasks
3. **Tasks**: Full task management with filtering and pagination
4. **Admin Panel**: User management (admin only)
5. **Profile**: User profile management

### Features

- **Responsive Design**: Works on desktop, tablet, and mobile
- **Real-time Updates**: Immediate feedback on actions
- **Toast Notifications**: Success/error messages
- **Loading States**: Visual feedback during API calls
- **Form Validation**: Client-side and server-side validation
- **Search & Filtering**: Advanced task filtering options
- **Pagination**: Efficient data loading for large datasets

## 🧪 Testing

### Manual Testing Checklist

#### Authentication
- [ ] User registration with valid email/password
- [ ] User login with correct credentials
- [ ] Login failure with incorrect credentials
- [ ] Logout functionality
- [ ] Protected route access control

#### Task Management
- [ ] Create new task with all fields
- [ ] View task list with pagination
- [ ] Filter tasks by status, priority, search
- [ ] Edit existing task
- [ ] Delete task (with confirmation)
- [ ] Task assignment to different users

#### Role-Based Access
- [ ] Regular user cannot access admin panel
- [ ] Admin can access all features
- [ ] User can only see their own tasks
- [ ] Admin can see all tasks
- [ ] Role-based task operations

#### Admin Panel
- [ ] View all users
- [ ] Search and filter users
- [ ] Change user roles
- [ ] Cannot change own role

## 🚀 Deployment

### Backend Deployment (Heroku)

1. Create a Heroku app
2. Set environment variables in Heroku dashboard
3. Connect to GitHub repository
4. Enable automatic deployments

### Frontend Deployment (Netlify/Vercel)

1. Build the frontend: `npm run build`
2. Deploy the `build` folder to your hosting service
3. Set environment variables in hosting dashboard
4. Configure redirects for client-side routing

### Environment Variables for Production

Make sure to set all required environment variables in your hosting platform:

#### Backend (Heroku)
```bash
heroku config:set NODE_ENV=production
heroku config:set MONGODB_URI=your-production-mongodb-uri
heroku config:set FRONTEND_URL=https://your-frontend-domain.com
heroku config:set FIREBASE_PROJECT_ID=your-firebase-project-id
heroku config:set FIREBASE_CLIENT_EMAIL=your-firebase-client-email
heroku config:set FIREBASE_PRIVATE_KEY="your-firebase-private-key"
```

#### Frontend (Netlify/Vercel)
```bash
REACT_APP_FIREBASE_API_KEY=your-firebase-api-key
REACT_APP_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
REACT_APP_FIREBASE_PROJECT_ID=your-firebase-project-id
REACT_APP_FIREBASE_STORAGE_BUCKET=your-project.appspot.com
REACT_APP_FIREBASE_MESSAGING_SENDER_ID=your-messaging-sender-id
REACT_APP_FIREBASE_APP_ID=your-firebase-app-id
REACT_APP_API_URL=https://your-backend-domain.com/api
```

## 🔧 Troubleshooting

### Common Issues

#### Firebase Authentication Errors
- Verify Firebase configuration in both frontend and backend
- Check if Authentication is enabled in Firebase Console
- Ensure service account has proper permissions

#### MongoDB Connection Issues
- Verify MongoDB is running (local) or connection string is correct (Atlas)
- Check network connectivity
- Verify database permissions

#### CORS Errors
- Ensure `FRONTEND_URL` is correctly set in backend environment
- Check if frontend URL matches the actual frontend domain

#### Build Errors
- Clear node_modules and reinstall: `rm -rf node_modules && npm install`
- Check Node.js version compatibility
- Verify all environment variables are set

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature-name`
3. Commit your changes: `git commit -am 'Add some feature'`
4. Push to the branch: `git push origin feature-name`
5. Submit a pull request

## 📞 Support

If you encounter any issues or have questions, please:

1. Check the troubleshooting section
2. Search existing issues in the repository
3. Create a new issue with detailed information

## 🎯 Future Enhancements

- [ ] Real-time notifications with WebSockets
- [ ] File attachments for tasks
- [ ] Task comments and collaboration
- [ ] Advanced reporting and analytics
- [ ] Mobile app with React Native
- [ ] Email notifications for task updates
- [ ] Calendar integration
- [ ] Task templates and recurring tasks
