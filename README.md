# 🚭 NoSmokeAI – Smart Surveillance for Smoking Detection & Identity Verification

**An AI-powered real-time smoking detection and identity verification system built with Deep Learning, YOLOv8, FaceNet, FastAPI, WebSockets, React, and MongoDB.**

NoSmokeAI is an intelligent surveillance solution designed to detect cigarette smoking in real time, identify registered individuals through facial recognition, and automate violation management through challan generation and email notifications.

The system supports live video monitoring through laptop webcams, mobile IP cameras, and CCTV/RTSP streams.

---

## 📌 Table of Contents

- [Introduction](#-introduction)
- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [Technology Stack](#-technology-stack)
- [How NoSmokeAI Works](#-how-nosmokeai-works)
- [Project Structure](#-project-structure)
- [Backend Setup](#-backend-setup-fastapi)
- [Frontend Setup](#-frontend-setup-react--vite)
- [WebSocket Communication Flow](#-websocket-communication-flow)
- [Database Design](#-database-design-mongodb)
- [Environment Configuration](#-environment-configuration)
- [Additional Installation](#-additional-installation)
- [Team Members](#-team-members)

---

## 🚀 Introduction

NoSmokeAI is an AI-powered surveillance system that combines object detection and facial recognition to identify individuals smoking in monitored environments.

The system automates smoking violation detection and management through:

- Real-time cigarette and smoking detection.
- Face detection and identity verification.
- Timestamp-based event tracking.
- Automated challan (penalty) generation.
- Email notifications for identified offenders.
- Secure offender and detection record storage in MongoDB.
- Live detection results and alerts through a React dashboard.

### Supported Camera Sources

| Camera Source | Support |
|---|---|
| Laptop Webcam | ✅ |
| Mobile/IP Camera | ✅ |
| CCTV / RTSP Stream | ✅ |
| Uploaded Images | ✅ |
| Uploaded Videos | ✅ |

---

## ✨ Key Features

### 🔍 1. Real-Time Smoking Detection

- Powered by the YOLOv8 deep learning model.
- Detects cigarette-related objects in live video streams.
- Supports image, video, webcam, and IP camera input.
- Displays detection labels and confidence scores.

### 👤 2. Face Recognition & Identity Verification

The system uses a two-stage facial recognition pipeline:

- **MTCNN:** Detects and extracts faces from video frames.
- **FaceNet:** Generates 512-dimensional facial embeddings.
- **MongoDB:** Stores registered users and their facial embeddings.
- **Face Matching:** Compares detected facial embeddings against registered users.

### ⚡ 3. FastAPI Backend

- REST APIs for image and video uploads.
- WebSocket endpoints for real-time video inference.
- Base64 image/frame processing.
- Integration with YOLOv8 and facial recognition models.
- Automated detection event management.

### 💻 4. React Dashboard

A responsive dashboard built with React and Tailwind CSS.

Dashboard modules include:

- Live Detection
- User Management
- Offender Records
- Challan Management
- Payment Management
- Detection History
- Admin Authentication

### 📩 5. Automated Email Alerts

- Sends email notifications to identified offenders.
- Uses SMTP-based email integration.
- Generates alerts when a smoking violation is confirmed.

### 🗄️ 6. MongoDB Database

Stores and manages:

- Registered user information.
- User profile images.
- Facial embeddings.
- Smoking detection events.
- Offender information.
- Challan records.
- Payment records.

---

## 🏗️ System Architecture

NoSmokeAI follows a frontend-backend architecture where React handles camera streaming and visualization, while FastAPI manages AI inference, facial recognition, and database operations.

### High-Level Architecture

```text
                  CAMERA INPUT
                       |
          +------------+------------+
          |            |            |
        Webcam      IP Camera     CCTV/RTSP
          |            |            |
          +------------+------------+
                       |
                  React Frontend
                       |
                Frame Extraction
                       |
                 Base64 Encoding
                       |
                 WebSocket (/ws/detect)
                       |
                FastAPI Backend
                       |
                YOLOv8 Detection
                       |
             Smoking Event Detected?
                       |
               +-------+-------+
               |               |
              No              Yes
               |               |
          Continue       Face Detection
          Monitoring       (MTCNN)
                               |
                         FaceNet Model
                               |
                      512-D Face Embedding
                               |
                      MongoDB Face Matching
                               |
                       Identity Verification
                               |
                      Detection Event Storage
                               |
                      Challan Generation
                               |
                       Email Notification
                               |
                      WebSocket Response
                               |
                       React Dashboard
                               |
                   Live Detection & Alerts
```

---

## 🛠️ Technology Stack

### Frontend

| Technology | Purpose |
|---|---|
| React.js | User interface |
| Vite | Frontend build tool |
| Tailwind CSS | UI styling |
| Axios | HTTP API requests |
| WebSockets | Real-time communication |
| Material UI | UI components |
| React Context API | Application state management |

### Backend

| Technology | Purpose |
|---|---|
| Python | Backend development |
| FastAPI | REST API and WebSocket server |
| YOLOv8 | Cigarette detection |
| MTCNN | Face detection and extraction |
| FaceNet | Facial feature extraction |
| OpenCV | Image and video processing |
| Pydantic | Data validation |
| SMTP | Email notifications |

### Database

| Technology | Purpose |
|---|---|
| MongoDB | User and detection data storage |
| MongoDB Atlas | Cloud database hosting |
| Base64 | Image representation |
| Facial Embeddings | Identity matching |

### Development Tools

- Visual Studio Code
- Postman
- Git & GitHub
- Python Virtual Environment
- IP Webcam Application

---

## ⚙️ How NoSmokeAI Works

The complete detection pipeline consists of the following steps:

### 1. Frame Capture

The camera captures live video frames.

Supported sources include:
- Laptop webcam.
- Mobile camera through IP Webcam.
- CCTV and RTSP streams.

### 2. Frame Conversion

The React frontend extracts video frames and converts them into Base64 format for transmission.

### 3. WebSocket Communication

The encoded frames are transmitted to the FastAPI backend through:

```text
/ws/detect
```

### 4. YOLOv8 Detection

The backend processes incoming frames using the trained YOLOv8 model.

The detection pipeline identifies cigarette-related objects and evaluates smoking-related events according to the trained model's classes.

### 5. Face Detection

When a smoking event is detected:

- MTCNN identifies the face.
- The detected face is extracted and preprocessed.
- The face image is passed to FaceNet.

### 6. Face Recognition

FaceNet generates a 512-dimensional facial embedding.

The generated embedding is compared with registered user embeddings stored in MongoDB to identify the individual.

### 7. Challan Generation

When the offender is successfully identified:

- A detection event is recorded.
- Offender details are retrieved.
- A challan is generated.
- Detection screenshots and timestamps are saved.

### 8. Email Notification

The system triggers an email notification using SMTP to alert the identified offender.

### 9. Frontend Visualization

The backend returns detection information to the React frontend.

The dashboard displays:

- Detection bounding boxes.
- Object labels.
- Confidence scores.
- Recognized user information.
- Real-time alerts.
- Detection history.

---

## 📂 Project Structure

```text
g-13_project_code/
│
├── backend/
│   ├── main.py
│   ├── alert.py
│   ├── best.pt
│   ├── requirements.txt
│   ├── .env
│   │
│   ├── challans/
│   │
│   └── screenshots/
│
├── frontend/
│   ├── public/
│   │
│   ├── src/
│   │   ├── components/
│   │   │   ├── ModelView.jsx
│   │   │   ├── Navbar.jsx
│   │   │   └── StudentTable.jsx
│   │   │
│   │   ├── assets/
│   │   │
│   │   ├── context/
│   │   │   └── AppContext.jsx
│   │   │
│   │   ├── pages/
│   │   │   ├── About.jsx
│   │   │   ├── AdminLogin.jsx
│   │   │   ├── Challan.jsx
│   │   │   ├── Database.jsx
│   │   │   ├── History.jsx
│   │   │   ├── Home.jsx
│   │   │   ├── Layout.jsx
│   │   │   └── LiveDetection.jsx
│   │   │
│   │   ├── utils/
│   │   │   └── ProtectedRoute.jsx
│   │   │
│   │   ├── App.jsx
│   │   ├── App.css
│   │   ├── index.css
│   │   └── main.jsx
│   │
│   ├── package.json
│   └── index.html
│
└── README.md
```

---

## 🔧 Backend Setup (FastAPI)

### Prerequisites

- Python 3.9+
- pip
- MongoDB (local installation or MongoDB Atlas)

### 1. Navigate to Backend

```powershell
cd backend
```

### 2. Create a Virtual Environment

```powershell
python -m venv venv
```

### 3. Activate Virtual Environment

```powershell
venv\Scripts\activate
```

### 4. Install Dependencies

```powershell
pip install -r requirements.txt
```

### 5. Configure Environment Variables

Create a `.env` file inside the backend directory and configure the required settings.

See [Environment Configuration](#-environment-configuration).

### 6. Start FastAPI Server

```powershell
uvicorn main:app --reload
```

**Backend URL:**

```text
http://localhost:8000
```

**API Documentation:**

```text
http://localhost:8000/docs
```

---

## 💻 Frontend Setup (React + Vite)

### Prerequisites

- Node.js
- npm

### 1. Navigate to Frontend

```powershell
cd frontend
```

### 2. Install Dependencies

```powershell
npm install
```

### 3. Start Development Server

```powershell
npm run dev
```

**Frontend URL:**

```text
http://localhost:5173
```

---

## 🔄 WebSocket Communication Flow

NoSmokeAI uses WebSockets to enable continuous communication between the React frontend and FastAPI backend.

### Communication Pipeline

```text
React Webcam
     |
     v
Frame Extraction
     |
     v
Base64 Encoding
     |
     v
WebSocket Connection
     |
     v
FastAPI Backend
     |
     v
YOLOv8 Inference
     |
     v
Smoking Detection
     |
     v
MTCNN + FaceNet
     |
     v
Identity Verification
     |
     v
MongoDB Storage
     |
     v
Challan + Email Alert
     |
     v
Detection Results
     |
     v
React Dashboard
```

### WebSocket Endpoint

```text
ws://localhost:8000/ws/detect
```

### Response Information

The backend sends detection results to the frontend, including information such as:

- Detected objects.
- Bounding box coordinates.
- Detection confidence.
- Face recognition status.
- Identified user information.
- Detection event details.

---

## 🗄️ Database Design (MongoDB)

NoSmokeAI uses MongoDB to manage registered users, facial embeddings, detection events, and offender information.

### 1. Students Collection

Stores registered student information and facial embeddings.

**Example Document:**

```json
{
  "_id": {
    "$oid": "68e0c9ed59fad51dec8c9354"
  },
  "name": "Bill Gates",
  "rollNo": "21CS02",
  "department": "CS",
  "email": "123@gmail.com",
  "phone": "72893742893",
  "image": "data:image/jpeg;base64,/9j",
  "status": "Active",
  "enrollmentDate": "2025-10-04",
  "encoding": [512]
}
```

### 2. Detections Collection

Stores smoking detection events and identity verification results.

**Example Document:**

```json
{
  "_id": {
    "$oid": "68eb7727d6e61e5baa693ef2"
  },
  "name": "Muzaffar",
  "rollNo": "21CS001",
  "department": "CS",
  "email": "muzaffarhussain11@gmail.com",
  "smokingDetected": true,
  "faceDetected": true,
  "confidence": 0.8612926602363586,
  "actionTaken": true,
  "timestamp": "2025-10-12T14:38:47.613675",
  "screenshotPath": "screenshots/recognized_smoking_20251012_143847_acf95d35.jpg",
  "screenshotSaved": true,
  "detectionType": "recognized_smoking",
  "track_id": 1,
  "recognized": true,
  "cooldown_start": 1760261927.6136754,
  "status": "resolved"
}
```

---

## 🔐 Environment Configuration

Create a `.env` file inside the `backend/` directory.

```env
# MongoDB Configuration
MONGO_URI=mongodb://localhost:27017
DB_NAME=smokerdb

# PDF Generation Configuration
WKHTMLTOPDF=E:\Program Files\wkhtmltopdf\bin\wkhtmltopdf.exe

# Storage Configuration
SCREENSHOTS_DIR=screenshots
CHALLANS_DIR=challans

# Email Configuration
SMTP_SERVER=smtp.gmail.com
SMTP_PORT=587
SENDER_EMAIL=your-email@gmail.com
SENDER_PASSWORD=your-app-password
```

> **Security Note:** Never commit your `.env` file, MongoDB credentials, or email app passwords to GitHub. Add `.env` to your `.gitignore` file.

---

## 📦 Additional Installation

### wkhtmltopdf Installation

NoSmokeAI uses `wkhtmltopdf` for PDF generation.

Windows users need to install it separately.

**Installation Steps:**

1. Visit the official website: https://wkhtmltopdf.org/downloads.html
2. Download the Windows installer.
3. Install the application.
4. Add the installation directory to your system PATH.

Alternatively, configure the executable path through the `WKHTMLTOPDF` environment variable.

---

## 👥 Team Members

**Project:** NoSmokeAI – Smart Surveillance for Smoking Detection and Identity Verification System

**Group:** G-13

Add your team members here:

| Name | Role |
|---|---|
| [Team Member 1] | AI/ML Developer |
| [Team Member 2] | Backend Developer |
| [Team Member 3] | Frontend Developer |
| [Team Member 4] | Database & Integration |

---

## 🎯 Project Objectives

NoSmokeAI aims to demonstrate how computer vision and deep learning can be integrated into real-world surveillance applications.

The project combines:

- Object detection using YOLOv8.
- Facial recognition using MTCNN and FaceNet.
- Real-time communication using WebSockets.
- API development using FastAPI.
- Frontend development using React.
- Automated event management using MongoDB.

**NoSmokeAI – Making Smart Surveillance Intelligent, Automated, and Real-Time.** 🚭

---

⭐ If you find this project interesting, consider giving the repository a star!
