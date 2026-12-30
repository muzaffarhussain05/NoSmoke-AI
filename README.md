NoSmoke AI: Smart Surveillance for Smoking
Detection and Identity Verification System

A real-time Cigarette Smoker Detection System powered by Deep Learning, FastAPI, WebSockets, React, OpenCV, and YOLOv8.
NoSmokeAI detects cigarette smokers in live video streams, identifies the person using Face Recognition, generates challans, sends email alerts, and securely stores all offender data in MongoDB.

📌 Table of Contents

Introduction

Features

System Architecture

Tech Stack

How NoSmokeAI Works

Project Folder Structure

Backend Setup (FastAPI)

Frontend Setup (React + Vite)

WebSocket Flow

Database Design (MongoDB)

Team Members



NoSmokeAI is an AI-powered surveillance system designed to detect cigarette smoking in real time and identify offenders using face recognition technologies.

The system ensures automation, discipline, and safety through:

Real-time cigarette detection

Face recognition

Timestamp & event tracking

Challan (Penalty) Generation

Email alert system for offenders

Secure storage in MongoDB

Supports multiple camera sources:

✔ Laptop webcam
✔ Mobile/IP camera (IP Webcam app)


 Features
🔹 Real-Time Detection

Uses YOLOv8 to detect persons that smoking cigarettes .

Works on images, videos, and live streams.

🔹 Face Recognition

MTCNN → face extraction

FaceNet → 512-D embeddings

Matches the offender against MongoDB registered users.

🔹 FastAPI Backend

REST API for uploads

WebSockets for live video inference

Base64 frame processing

🔹 React Frontend

Clean UI using React + TailwindCSS

Live camera preview

Live detection updates

Dashboard, Users, Offenders, Challans, Payments

🔹 MongoDB Database

Stores:

User details

Images (Base64)

Embeddings

Detection events

Challans & Payments



Tech Stack

Frontend

React (Vite)

TailwindCSS

Axios

WebSockets

Material UI / Custom Components

Backend

FastAPI

Python

YOLOv8 (Ultralytics)

MTCNN, FaceNet

OpenCV

Pydantic

Database

MongoDB Atlas / Local

Tools

Postman

VS Code

GitHub

Python Virtual Environment



🚀 How NoSmokeAI Works
1️⃣ Frame Capture

Camera → React Live Feed
Supports webcam, IP camera, or CCTV (RTSP).

2️⃣ Convert to Base64

React converts each frame.

3️⃣ Send via WebSocket

Base64 sent to FastAPI /ws/detect.

4️⃣ YOLOv8 Detection

Backend detects:

cigarette

smoke

smoking posture

5️⃣ Face Recognition

If smoking detected:

MTCNN extracts face

FaceNet → embeddings

Match with MongoDB users

6️⃣ Generate Challan

Save event

Trigger email

7️⃣ Display on Frontend

Bounding boxes + alert popups.


6️⃣ Return Results to Frontend

Bounding boxes, labels, confidence → displayed on screen.







📁 Project Folder Structure
g-13_project_code/
│
├── backend/
│   ├── main.py
│   └── alert.py
│   └── best.pt
│   └── challans/
│   └── screenshots/
│   └── requirements.txt
│   └── .env
│
frontend/
│
├── public/
│
├── src/
│   ├── components/
│   │    ├── ModelView.jsx
│   │    ├── Navbar.jsx
│   │    └── StudentTable.jsx
│   │
│   ├── assets/
│   │    └──
│   │
│   ├── context/
│   │    └── AppContext.jsx
│   │
│   ├── pages/
│   │    ├── About.jsx
│   │    ├── AdminLogin.jsx
│   │    ├── Challan.jsx
│   │    ├── Database.jsx
│   │    ├── History.jsx
│   │    ├── Home.jsx
│   │    ├── Layout.jsx
│   │    ├── LiveDetection.jsx        
│   │
│   ├── utils/
│   │    └── ProtectedRoute.jsx         → Role-based route protection
│   │
│   │
│   │
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   └── main.jsx
│
└── package.json
│
└── index.html
│
└── readme.md






⚙️ Backend Setup (FastAPI)
1️⃣ Create Virtual Environment
python -m venv venv
venv\Scripts\activate

2️⃣ Install Requirements
pip install -r requirements.txt

3️⃣ Run FastAPI Server
uvicorn app:app --reload


Backend runs at:
📌 http://localhost:8000



🖥️ Frontend Setup (React + Vite)
1️⃣ Install Dependencies
npm install

2️⃣ Start App
npm run dev


Frontend runs at:
📌 http://localhost:5173



🔄 WebSocket Flow (Real-Time Flow)

React Webcam → Base64 → WebSocket
⬇
FastAPI → YOLOv8 → Smoking detected
⬇
Face Recognition
⬇
Generate Challan + Save Event
⬇
Send Email Alert
⬇
Return bounding boxes to frontend
⬇
React displays results




Database Design (MongoDB)

Students Collection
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
  "encoding": [512 ]
}


Detections Collection

{
  "_id": {
    "$oid": "68eb7727d6e61e5baa693ef2"
  },
  "name": "Muzaffar ",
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




Installation Notes:
For Windows users - You'll need to install wkhtmltopdf separately:

Download from: https://wkhtmltopdf.org/downloads.html

Add the installation directory to your system PATH

Or set the WKHTMLTOPDF environment variable to point to the binary



Environment Variables:
Your app uses these environment variables (set in .env file):

.env
MONGO_URI=mongodb://localhost:27017
DB_NAME=smokerdb
WKHTMLTOPDF=e:\Program Files\wkhtmltopdf\bin\wkhtmltopdf.exe
SCREENSHOTS_DIR=screenshots
CHALLANS_DIR=challans
# Email Configuration (for alert.py)
SMTP_SERVER=smtp.gmail.com
SMTP_PORT=587
SENDER_EMAIL=your-email@gmail.com
SENDER_PASSWORD=your-app-password


