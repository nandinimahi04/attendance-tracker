# Attendance System Demo

A comprehensive attendance management system built with React, Node.js, and MongoDB. This application provides a modern interface for tracking and managing attendance with real-time analytics and reporting.

## Features

### For Users
- **User Authentication**: Secure login and session management
- **Attendance Tracking**: Mark attendance with date and time stamps
- **Dashboard**: Personal attendance overview and statistics
- **Export Data**: Download attendance records in Excel format

### For Administrators
- **Admin Panel**: Complete system management
- **User Management**: Add, edit, and delete users
- **Attendance Reports**: Comprehensive attendance analytics
- **Data Visualization**: Charts and graphs for attendance trends
- **Bulk Operations**: Export and import attendance data

## Tech Stack

### Frontend
- **React 18.2.0**: Modern UI framework with hooks
- **React Router DOM**: Client-side routing
- **Axios**: HTTP client for API communication
- **Recharts**: Data visualization library
- **React Icons**: Icon library
- **Date-fns**: Date manipulation utilities
- **XLSX**: Excel file generation

### Backend
- **Node.js**: JavaScript runtime
- **Express.js**: Web framework
- **MongoDB**: NoSQL database
- **Mongoose**: MongoDB object modeling
- **bcryptjs**: Password hashing
- **Express Sessions**: Session management
- **CORS**: Cross-origin resource sharing

## Project Structure

```
attendance-system-demo/
├── frontend/                 # React frontend application
│   ├── src/
│   │   ├── components/      # React components
│   │   ├── pages/          # Page components
│   │   ├── utils/          # Utility functions
│   │   └── App.js          # Main application component
│   ├── public/             # Static files
│   └── package.json        # Frontend dependencies
├── backend/                 # Node.js backend API
│   ├── controllers/        # Route controllers
│   ├── models/            # Database models
│   ├── routes/            # API routes
│   ├── middleware/        # Custom middleware
│   ├── config/            # Configuration files
│   ├── scripts/           # Database setup scripts
│   └── server.js          # Server entry point
├── package.json           # Root package.json with scripts
└── README.md              # Project documentation
```

## Quick Start

### Prerequisites

- Node.js 16+ and npm
- MongoDB installed and running
- Git

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/nandinimahi04/attendance-system-demo.git
   cd attendance-system-demo
   ```

2. **Install dependencies**
   ```bash
   npm run install-all
   ```

3. **Set up environment variables**
   ```bash
   # Create .env file in backend directory
   cd backend
   cp .env.example .env
   ```
   
   Edit `.env` with your configuration:
   ```env
   PORT=5000
   MONGODB_URI=mongodb://localhost:27017/attendance-system
   SESSION_SECRET=your-secret-key
   ```

4. **Set up database**
   ```bash
   npm run setup
   ```

5. **Create admin user**
   ```bash
   npm run create-admin
   ```

6. **Start development servers**
   ```bash
   npm run dev
   ```

   The application will be available at:
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:5000

## API Endpoints

### Authentication
```http
POST /api/auth/login
POST /api/auth/logout
GET /api/auth/user
```

### User Management
```http
GET /api/users
POST /api/users
PUT /api/users/:id
DELETE /api/users/:id
```

### Attendance
```http
POST /api/attendance/mark
GET /api/attendance/user/:userId
GET /api/attendance/report
GET /api/attendance/export
```

## Database Schema

### User Model
```javascript
{
  username: String,
  email: String,
  password: String, // Hashed
  role: String, // 'user' | 'admin'
  createdAt: Date,
  updatedAt: Date
}
```

### Attendance Model
```javascript
{
  userId: ObjectId,
  date: Date,
  checkIn: Date,
  checkOut: Date,
  status: String, // 'present' | 'absent' | 'late'
  notes: String,
  createdAt: Date
}
```

## Scripts

```bash
npm run install-all    # Install all dependencies
npm run dev           # Start development servers
npm run build         # Build for production
npm run start         # Start production server
npm run setup         # Setup database
npm run create-admin  # Create admin user
```

## Features in Detail

### Attendance Tracking
- **Check-in/Check-out**: Mark attendance with timestamps
- **Automatic Status**: Calculate attendance status based on time
- **Daily Records**: Maintain daily attendance logs
- **Monthly Reports**: Generate monthly attendance summaries

### Data Analytics
- **Attendance Charts**: Visual representation of attendance data
- **Trend Analysis**: Track attendance patterns over time
- **User Statistics**: Individual attendance metrics
- **Export Reports**: Download reports in Excel format

### User Management
- **Role-based Access**: Admin and user roles
- **Secure Authentication**: Password hashing and sessions
- **Profile Management**: Update user information
- **Bulk Operations**: Import/export user data

## Deployment

### Local Development
```bash
# Start MongoDB
mongod

# Run development servers
npm run dev
```

### Production Deployment
```bash
# Build frontend
cd frontend && npm run build

# Start production server
cd ../backend && npm start
```

### Docker Deployment
```bash
# Build and run with Docker
docker-compose up -d
```

## Environment Variables

Create `.env` file in backend directory:

```env
# Server Configuration
PORT=5000
NODE_ENV=development

# Database
MONGODB_URI=mongodb://localhost:27017/attendance-system

# Session Management
SESSION_SECRET=your-super-secret-session-key

# CORS
FRONTEND_URL=http://localhost:3000
```

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Make your changes
4. Commit changes: `git commit -m 'Add amazing feature'`
5. Push to branch: `git push origin feature/amazing-feature`
6. Open a Pull Request

## License

This project is licensed under the MIT License.

## Author

- **Nandini Maheshwaram** - *Initial work* - [nandinimahi04](https://github.com/nandinimahi04)

## Acknowledgments

- React team for the amazing framework
- Express.js for the robust backend framework
- MongoDB for the flexible database solution
- All contributors and users of this project

## Support

For support and questions:

- Create an issue in the GitHub repository
- Email: nandini.mahi@example.com
- GitHub: [nandinimahi04](https://github.com/nandinimahi04)

---

**Built with ❤️ using React, Node.js, and MongoDB**
