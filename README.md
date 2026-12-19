# 🚨 ResQCloud
### AI-Assisted Disaster Incident Management and Coordination Platform

ResQCloud is a full-stack, web-based disaster incident management platform designed to streamline emergency reporting, incident prioritization, monitoring and responder coordination.

The platform provides a centralized environment where citizens can report emergency incidents, responders can manage incidents, and administrators can monitor and coordinate activities through a unified dashboard.

By integrating modern web technologies, database management, map-based visualization and machine learning, ResQCloud aims to support faster and more organized disaster incident management.

---

## 📌 Table of Contents

- About the Project
- Problem Statement
- Objectives
- Key Features
- Technology Stack
- Machine Learning Component
- System Architecture
- Project Structure
- Installation and Setup
- API Documentation
- Project Presentation
- Team Members
- Future Scope

---

## 🎯 Problem Statement

During emergencies and disasters, managing incident information and coordinating response activities can be challenging.

Information may be scattered across different communication channels, making it difficult to monitor incidents, identify urgent situations and coordinate responders effectively.

ResQCloud aims to address these challenges through a centralized incident management platform.

---

## 💡 Project Objectives

- Provide a centralized platform for emergency incident reporting.
- Enable role-based access for citizens, responders and administrators.
- Assist in incident prioritization using machine learning.
- Provide map-based visualization of incident locations.
- Support incident monitoring and status tracking.
- Improve coordination between different user roles.
- Maintain structured incident information through a database.

---

## ✨ Key Features

### 1. Citizen Module
- Citizen registration and login.
- Emergency incident reporting.
- Submission of incident details.
- Tracking of reported incidents.

### 2. Responder Module
- Responder authentication.
- Incident viewing and management.
- Incident status updates.
- Support for emergency response coordination.

### 3. Administrator Module
- Centralized incident monitoring.
- User and incident management.
- Dashboard-based monitoring.
- Overview of reported emergencies.

### 4. AI-Assisted Incident Prioritization
- Analysis of incident descriptions.
- Text-based feature extraction.
- Machine-learning-assisted priority classification.
- Support for identifying potentially urgent incidents.

### 5. Map-Based Visualization
- Interactive map integration.
- Geographical visualization of reported incidents.
- Location-based incident monitoring.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, JavaScript |
| Frontend Build Tool | Vite |
| Styling | Tailwind CSS |
| Backend | Python, FastAPI |
| Database | PostgreSQL |
| Database ORM | SQLAlchemy |
| Database Fallback | SQLite |
| Authentication | JWT |
| Password Security | bcrypt / password hashing |
| Machine Learning | Scikit-learn |
| Text Processing | TF-IDF |
| Classification Algorithm | Logistic Regression |
| Text Similarity | Cosine Similarity |
| Maps | Leaflet, OpenStreetMap |
| API Communication | Axios |
| API Testing | FastAPI Swagger UI |

---

## 🤖 Machine Learning Component

ResQCloud incorporates a machine-learning component to assist with incident priority classification.

### Technologies Used

**1. TF-IDF (Term Frequency–Inverse Document Frequency)**

Converts incident descriptions into numerical feature representations that can be processed by machine-learning algorithms.

**2. Logistic Regression**

A supervised machine-learning classification algorithm used to predict incident priority categories from text features.

**3. Cosine Similarity**

Measures similarity between text representations and can support text comparison and duplicate detection.

### Example Workflow

1. A citizen submits an incident description.
2. The text is processed using TF-IDF.
3. The classification model analyses the extracted features.
4. The system generates a priority prediction.
5. The prediction assists incident management and prioritization.

*Note: Machine-learning predictions are intended as decision support and should not replace decisions made by authorized emergency personnel.*

---

## 🏗️ System Architecture

ResQCloud follows a client-server architecture.

### Application Workflow

**Frontend → Backend API → Application Logic → Database**

- **Frontend:** React provides the user interface.
- **API Layer:** FastAPI handles client requests.
- **Application Layer:** Python processes application logic and machine-learning functionality.
- **Database Layer:** PostgreSQL stores structured application information.
- **Mapping Layer:** Leaflet and OpenStreetMap support geographical visualization.

---

## 📂 Project Structure

```text
ResQCloud/
│
├── backend/
│   ├── app/
│   │   ├── ai/
│   │   ├── data/
│   │   ├── database/
│   │   ├── models/
│   │   ├── routers/
│   │   ├── schemas/
│   │   ├── services/
│   │   ├── utils/
│   │   ├── main.py
│   │   └── seed.py
│   │
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── database/
│
├── docs/
│   └── ResQCloud-PPT.pptx
│
├── edge/
│
├── .env.example
├── .gitignore
└── README.md
```

---

## ⚙️ Installation and Setup

### Prerequisites

Install the following:

- Python 3.12
- Node.js 18 or above
- npm
- Git
- PostgreSQL (if using PostgreSQL instead of the configured SQLite fallback)

### Step 1: Clone the Repository

```bash
git clone https://github.com/Preksha2006/ResQCloud.git
```

```bash
cd ResQCloud
```

### Step 2: Backend Setup

Open a terminal:

```bash
cd backend
```

Create a virtual environment:

```bash
py -3.12 -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### Step 3: Configure Environment Variables

Go back to the project root.

Copy `.env.example` to `.env` and configure the required environment variables according to the example file.

Do not commit your actual `.env` file or expose database credentials.

### Step 4: Initialize Database

Configure the database connection according to the project configuration.

The backend includes a SQLite fallback when PostgreSQL is unavailable, provided the fallback is enabled in the application configuration.

### Step 5: Seed Initial Data

From the backend directory, execute:

```bash
python -m app.seed
```

### Step 6: Start Backend Server

From the backend directory:

```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

Backend API:

http://localhost:8000

Interactive API documentation:

http://localhost:8000/docs

### Step 7: Frontend Setup

Open another terminal:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Frontend:

http://localhost:5173

---

## 📡 API Documentation

ResQCloud uses FastAPI to provide REST API endpoints for frontend-backend communication.

Interactive API documentation is available through Swagger UI:

http://localhost:8000/docs

This interface allows developers to explore and test available API endpoints.

---

## 📊 Project Presentation

The complete project presentation includes the project introduction, architecture, implementation details, technologies and application screenshots.

📑 **[View ResQCloud Project Presentation](docs/ResQCloud-PPT.pptx)**

---

## 👩‍💻 Team Members

Developed as an academic project at **Vishwakarma Institute of Technology (VIT), Pune**.

| Name | Roll Number |
|---|---:|
| Nandini Sachin Jaiswal | 75 |
| Ashwini Eknath Dhote | 76 |
| Pranav Ravindra Patil | 77 |
| Preksha Abhijeet Tharwal | 79 |

**Department:** Computer Engineering (Software Engineering)

**Project Guide:** Prof. Madhura E. Sanap

---

## 🚀 Future Scope

- Integration with authorized emergency-response services.
- Improved machine-learning models using larger verified datasets.
- Real-time emergency notifications.
- Advanced incident analytics and reporting.
- Enhanced system scalability and cloud deployment.
- Integration with verified weather and disaster information sources.

---

## 🔐 Security and Scope

ResQCloud is an academic software project prototype.

It demonstrates incident reporting, role-based access, incident management and AI-assisted prioritization.

The platform is not an official emergency-response service and should not be considered a replacement for government emergency numbers or disaster-management authorities.

---

## 📜 License

No open-source license has currently been specified.

Please contact the project contributors for permission before reusing or distributing the project.

---

### ⭐ If you find this project interesting, consider starring the repository!

**GitHub Repository:**  
https://github.com/Preksha2006/ResQCloud
