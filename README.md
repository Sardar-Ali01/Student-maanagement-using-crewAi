# Student Onboarding Management System

A comprehensive student management platform powered by AI agents using CrewAI. This system automates student onboarding tasks including quiz generation, video submission analysis, automated grading, and email notifications.

## 🚀 Features

### For Administrators
- **AI-Powered Quiz Generation**: Automatically generate quizzes using OpenAI GPT-4 or Google Gemini
- **Student Management**: Track and manage student profiles and progress
- **Video Analysis**: AI agents analyze student video submissions
- **Automated Grading**: Intelligent quiz grading with detailed feedback
- **Notification System**: Automated email notifications to students

### For Students
- **Quiz Taking**: Interactive quiz interface with multiple-choice questions
- **Video Submissions**: Upload and track video assignments
- **Progress Tracking**: View quiz results and performance metrics
- **Real-time Notifications**: Receive updates on assignments and grades

## 🛠️ Tech Stack

### Backend
- **FastAPI**: Modern Python web framework
- **CrewAI**: AI agent orchestration framework
- **OpenAI GPT-4**: Primary LLM for quiz generation
- **Google Gemini**: Fallback LLM
- **Firebase**: Authentication and database
- **SendGrid**: Email notification service

### Frontend
- **React 18**: UI framework
- **React Router**: Navigation
- **Tailwind CSS**: Styling
- **Axios**: HTTP client
- **Firebase SDK**: Authentication integration
- **React Hook Form**: Form management
- **Lucide React**: Icon library

## 📋 Prerequisites

- Python 3.8+
- Node.js 16+
- npm or yarn
- Firebase account
- OpenAI API key
- Google AI API key (optional, for fallback)
- SendGrid API key (for email notifications)

## ⚙️ Installation

### 1. Clone the Repository
```bash
git clone <repository-url>
cd student-onboarding-managment-syestem-main
```

### 2. Backend Setup

```bash
cd backend

# Create virtual environment
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### 3. Frontend Setup

```bash
cd frontend

# Install dependencies
npm install
```

## 🔧 Configuration

### Backend Configuration

Create a `.env` file in the `backend` directory:

```env
# OpenAI Configuration
OPENAI_API_KEY=your_openai_api_key_here

# Google AI Configuration (optional)
GOOGLE_API_KEY=your_google_api_key_here

# Firebase Configuration
FIREBASE_PROJECT_ID=your_firebase_project_id
FIREBASE_PRIVATE_KEY=your_firebase_private_key
FIREBASE_CLIENT_EMAIL=your_firebase_client_email

# SendGrid Configuration
SENDGRID_API_KEY=your_sendgrid_api_key
SENDGRID_FROM_EMAIL=your_email@example.com

# Application Settings
SECRET_KEY=your_secret_key_here
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

### Frontend Configuration

Create a `.env` file in the `frontend` directory:

```env
REACT_APP_API_URL=http://localhost:8000
REACT_APP_FIREBASE_API_KEY=your_firebase_api_key
REACT_APP_FIREBASE_AUTH_DOMAIN=your_firebase_auth_domain
REACT_APP_FIREBASE_PROJECT_ID=your_firebase_project_id
REACT_APP_FIREBASE_STORAGE_BUCKET=your_firebase_storage_bucket
REACT_APP_FIREBASE_MESSAGING_SENDER_ID=your_firebase_messaging_sender_id
REACT_APP_FIREBASE_APP_ID=your_firebase_app_id
```

## 🚀 Running the Application

### Start Backend Server

```bash
cd backend
python main.py
```

The API will be available at `http://localhost:8000`

API documentation: `http://localhost:8000/docs`

### Start Frontend Development Server

```bash
cd frontend
npm start
```

The application will open at `http://localhost:3000`

## 📁 Project Structure

```
student-onboarding-managment-syestem-main/
├── backend/
│   ├── app/
│   │   ├── agents/              # CrewAI agents
│   │   │   ├── email_notifier.py
│   │   │   ├── quiz_generator.py
│   │   │   ├── quiz_grader.py
│   │   │   └── video_analyzer.py
│   │   ├── core/                # Core configuration
│   │   │   ├── config.py
│   │   │   └── firebase.py
│   │   ├── models/              # Pydantic schemas
│   │   │   └── schemas.py
│   │   └── routers/             # API endpoints
│   │       ├── admin.py
│   │       ├── auth.py
│   │       ├── notifications.py
│   │       ├── quizzes.py
│   │       ├── student.py
│   │       ├── students.py
│   │       └── videos.py
│   ├── main.py                  # FastAPI application
│   └── requirements.txt
│
└── frontend/
    ├── public/
    ├── src/
    │   ├── components/          # Reusable components
    │   │   ├── layout/
    │   │   └── ui/
    │   ├── config/              # Configuration files
    │   ├── contexts/            # React contexts
    │   ├── pages/               # Page components
    │   │   ├── admin/           # Admin pages
    │   │   ├── shared/          # Shared pages
    │   │   └── student/         # Student pages
    │   ├── App.js
    │   └── index.js
    └── package.json
```

## 🔌 API Endpoints

### Authentication
- `POST /api/auth/signup` - User registration
- `POST /api/auth/login` - User login

### Students
- `GET /api/students` - List all students
- `GET /api/students/{id}` - Get student details
- `PUT /api/students/{id}` - Update student profile

### Quizzes
- `POST /api/quizzes/generate` - Generate quiz using AI
- `GET /api/quizzes` - List all quizzes
- `GET /api/quizzes/{id}` - Get quiz details
- `POST /api/quizzes/{id}/submit` - Submit quiz answers

### Videos
- `POST /api/videos/upload` - Upload video submission
- `GET /api/videos` - List video submissions
- `GET /api/videos/{id}/analysis` - Get AI video analysis

### Notifications
- `GET /api/notifications` - Get user notifications
- `POST /api/notifications/send` - Send notification

### Admin
- `GET /api/admin/dashboard` - Admin dashboard statistics
- `POST /api/admin/quizzes` - Create quiz manually

## 🤖 AI Agents

### Quiz Generator Agent
Generates educational quizzes with multiple-choice questions using OpenAI GPT-4 or Google Gemini.

### Video Analyzer Agent
Analyzes student video submissions for content quality and relevance.

### Quiz Grader Agent
Automatically grades student quiz submissions and provides feedback.

### Email Notifier Agent
Sends automated email notifications to students about assignments, grades, and updates.

## 🧪 Testing

```bash
# Backend tests
cd backend
pytest

# Frontend tests
cd frontend
npm test
```

## 📝 License

This project is licensed under the MIT License.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📧 Support

For support and questions, please open an issue in the repository.

---

Built with ❤️ using CrewAI and modern web technologies

