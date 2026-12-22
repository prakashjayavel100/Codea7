# Codea7 – AI-Powered Green Education Platform

**Turning environmental awareness into measurable real-world action.**

Codea7 is a web-based Green Education and Environmental Engagement Platform that connects environmental learning with practical activities. Students can participate in environmental initiatives, submit activity evidence, receive AI-assisted verification, learn through generated quizzes, and earn points and achievements. College administrators can manage students and monitor participation through a centralized dashboard.

## Live Application

| Component | Link |
|---|---|
| Live Frontend | https://codea7-frontend-fiov2odoh-tech-jayam.vercel.app/ |
| Backend API | https://codea7.onrender.com |
| Swagger API Documentation | https://codea7.onrender.com/docs |
| Demo Video Folder | [Watch the Codea7 demonstration on Google Drive](https://drive.google.com/drive/folders/1jnB4hUc3BiWwL3_xtxAb-eVbY_uUHbyI?usp=drive_link) |
| GitHub Repository | https://github.com/prakashjayavel100/Codea7 |

> Swagger is available at `/docs` if API documentation is enabled in the deployed backend.

## 1. Project Overview

Environmental education is often delivered through lessons, awareness campaigns, and occasional events. However, it can be difficult for institutions to consistently encourage practical participation, verify submitted activities, and measure student engagement.

Codea7 addresses this challenge through a unified platform that combines:

- AI-based image and activity assessment
- YOLO object detection
- GPS-based location validation
- Generative AI for activity evaluation
- Retrieval-Augmented Generation (RAG) for learning quizzes
- SMTP-based email invitations
- Student points, streaks, badges, and leaderboards
- College-level administration and activity monitoring

Students can select an environmental activity, capture evidence, submit their location, and receive an automated assessment. They can also learn environmental topics through quizzes generated from learning documents uploaded by administrators.

## 2. Problem Statement

Institutions face several challenges when organizing and tracking environmental activities:

1. Environmental awareness does not always lead to regular practical participation.
2. Tracking each student's contribution manually requires time and effort.
3. Submitted photographs may not provide enough context to assess an activity.
4. It can be difficult to confirm whether an activity was performed within an approved area.
5. Students need motivation to continue participating after a one-time event.
6. Environmental learning material is not always connected to practical activities or personalized assessments.

## 3. Proposed Solution

Codea7 creates a digital workflow for environmental participation and learning.

- College administrators manage students within their institution.
- Students access activities through their dashboard.
- Students capture before-and-after photographs and submit GPS coordinates.
- The backend processes the submitted evidence using computer vision and AI-assisted evaluation.
- GPS coordinates are checked against the configured college location and permitted distance.
- The system records the verification outcome and awards points according to the application's evaluation logic.
- Students use learning resources and complete AI-generated environmental quizzes.
- Dashboards display activity history, achievements, and leaderboard information.

## 4. User Roles and Main Modules

### 4.1 College Administrator

- College administrator registration and login.
- Manage students associated with the administrator's college.
- Add student details, including relevant academic information.
- Send student invitation emails.
- Monitor student activity submissions and progress.
- View student points, streaks, and achievements.
- Upload environmental learning documents for the quiz module.

### 4.2 Student

- Sign in through the student account.
- View and select available environmental activities.
- Capture activity photographs using the camera.
- Submit before-and-after evidence.
- Submit GPS location information with the activity.
- View AI-assisted verification results.
- Track activity history and points.
- Complete environmental learning quizzes.
- View leaderboard position and earned badges.

## 5. AI-Based Environmental Activity Verification

Codea7 combines computer vision and language-model evaluation to assess submitted activity evidence.

### 5.1 YOLO Object Detection

YOLO (You Only Look Once) is used for object detection in activity images. Detection categories used by the project include:

- Person
- Plastic waste
- Greenery

YOLO detects objects and returns their locations in the image as bounding boxes, along with class predictions and confidence values.

For activities involving cleaning, the system can use detections from the before-and-after images to help assess visible changes. For example, it can examine whether the visible amount of waste appears to have reduced after the activity.

**Why YOLO is used:**

- Detects multiple objects in an image.
- Provides object locations through bounding boxes.
- Helps extract structured visual evidence from photographs.
- Supports automated analysis instead of relying only on manual image review.

YOLO detections are one part of the verification process; they should not be treated as conclusive proof of an activity by themselves.

### 5.2 LLM-Based Activity Evaluation

The project integrates a Qwen language model through the configured inference/API workflow, including Groq where configured.

The evaluation module uses activity information and computer-vision results to support:

- Activity relevance assessment.
- Before-and-after cleaning progress assessment.
- Explanation of the evaluation result.
- Activity scoring according to the application's evaluation logic.

The language model provides an assessment based on available evidence. The final result depends on the backend's configured verification rules and model integration.

## 6. GPS-Based Location Verification

Codea7 uses browser/device geolocation to obtain the student's geographical coordinates during activity submission.

A GPS location is represented using latitude and longitude. The backend compares the submitted coordinates with the configured college location. A permitted distance threshold (configured for the project, approximately 300 metres) is used to determine whether the submitted location falls within the allowed area.

### GPS verification flow

1. The student starts an environmental activity submission.
2. The application requests location permission from the browser or device.
3. The device provides latitude and longitude.
4. The coordinates are sent to the backend with the activity submission.
5. The backend compares the submitted coordinates with the configured college coordinates.
6. The distance is checked against the allowed geofence threshold.
7. The location validation result is considered as part of submission verification.

**Important limitation:** Standard device GPS can be inaccurate or spoofed. GPS validation is a location signal, not cryptographic proof of physical presence. Stronger anti-spoofing measures can be added in future versions.

## 7. SMTP-Based Student Invitation Email

Codea7 includes an email invitation workflow for student onboarding. When a college administrator adds a student, the backend can send an invitation email using a configured SMTP server.

### Invitation workflow

1. The college administrator enters the student's details.
2. The backend creates the student invitation.
3. The email service connects to the configured SMTP server.
4. An invitation email is sent to the student's email address.
5. The student opens the invitation link.
6. The student completes account setup by creating a password.
7. The student can then sign in using the registered credentials.

SMTP transfers outgoing invitation emails through the configured email provider. SMTP credentials and other sensitive settings must be stored as environment variables and must never be committed to GitHub.

## 8. RAG-Based Green Education Quiz

Codea7 uses Retrieval-Augmented Generation (RAG) to generate environmental learning quizzes from administrator-provided documents.

Instead of depending only on a language model's general knowledge, RAG retrieves relevant content from uploaded learning material and supplies that context to the model.

### RAG workflow

1. An administrator uploads an environmental learning PDF.
2. The backend extracts text from the document.
3. The extracted content is prepared for retrieval, including splitting it into suitable text chunks where implemented.
4. The quiz workflow retrieves relevant content for the student's quiz request.
5. The retrieved context is passed to the configured Qwen/LLM integration.
6. The model generates quiz questions based on the available learning content.
7. Questions are presented to the student, with shuffling where supported by the application.

### Why RAG is useful

- Grounds generated questions in the uploaded learning material.
- Allows administrators to provide topic-specific content.
- Makes it easier to update learning material without hard-coding every question.
- Connects environmental learning with the institution's selected curriculum or resources.

## 9. Gamification and Student Engagement

To encourage consistent participation, Codea7 includes:

- Points for eligible or verified activities.
- Activity history.
- Daily participation streaks.
- Achievement badges for milestones.
- Student leaderboard.

These features help students track their participation and encourage continued engagement in environmental initiatives.

## 10. High-Level System Architecture

```text
                   STUDENT / COLLEGE ADMIN
                             |
                             v
                       WEB FRONTEND
                             |
                             v
                         BACKEND API
                             |
       +---------------------+----------------------+
       |                     |                      |
       v                     v                      v
 AUTHENTICATION         ACTIVITY MODULE          QUIZ MODULE
       |                     |                      |
       v                     +----------+-----------+
  JWT / PASSWORD                        |
    SECURITY                 +----------+----------+
                             |                     |
                             v                     v
                       GPS VALIDATION        IMAGE ANALYSIS
                                                   |
                                                   v
                                             YOLO DETECTION
                                                   |
                             +---------------------+
                             |
                             v
                       AI-ASSISTED EVALUATION
                             |
                             v
                       VERIFICATION RESULT
                             |
                             v
                     POINTS / BADGES /
                       LEADERBOARD

 ADMIN DOCUMENT UPLOAD --> DOCUMENT PROCESSING --> RETRIEVAL
                                                   |
                                                   v
                                             QWEN / LLM
                                                   |
                                                   v
                                            GENERATED QUIZ

 ADMIN ADDS STUDENT --> SMTP EMAIL SERVICE --> INVITATION EMAIL

                             |
                             v
                          DATABASE
```

## 11. Technology Overview

The following table describes the technology areas used by the project. Exact package versions and service configuration should be checked in the repository and deployment settings.

| Area | Technology / Component | Purpose |
|---|---|---|
| Frontend | React and JavaScript | User interface and client-side workflows |
| Maps | Leaflet, where configured | Map and location visualization |
| Backend | Project backend API | Business logic and API endpoints |
| API style | REST | Communication between frontend and backend |
| Authentication | JWT and password hashing | Authentication and password protection |
| Computer Vision | YOLO | Object detection in activity images |
| Generative AI | Qwen / configured LLM API | Activity evaluation and quiz generation |
| AI Inference | Groq API, where configured | Model inference integration |
| Retrieval | RAG pipeline | Retrieve document context for quiz generation |
| Email | SMTP | Student invitation emails |
| Database | MongoDB Atlas | Cloud data persistence |
| Frontend Hosting | Vercel | Frontend deployment |
| Backend Hosting | Render | Backend deployment |
| API Documentation | Swagger / OpenAPI, if enabled | API exploration and testing |
| Source Control | Git and GitHub | Version control and collaboration |

## 12. Authentication and Security

The platform separates college administrator and student workflows.

Security-related mechanisms include:

- JWT-based authentication.
- Password hashing rather than storing plain-text passwords.
- Protected backend endpoints.
- College-specific access to student management.
- Invitation-based student onboarding.
- Environment variables for credentials and API keys.
- CORS configuration for frontend-backend communication.

Secrets such as database connection strings, SMTP passwords, JWT secrets, and AI API keys must not be placed in source code or public documentation.

## 13. Local Setup

The commands below are a general setup outline. Use the actual folder names, environment variable names, and start commands defined in the repository.

### Prerequisites

- Git
- Node.js and npm
- Python, if required by the backend
- MongoDB connection
- Required AI provider credentials
- SMTP credentials for invitation email functionality

### Clone the repository

```bash
git clone https://github.com/prakashjayavel100/Codea7.git
cd Codea7
```

### Frontend

Move into the frontend directory used by the repository, install dependencies, and start the development server.

```bash
cd frontend
npm install
npm run dev
```

Configure the frontend API base URL using the environment variable name expected by the source code.

### Backend

Move into the backend directory used by the repository and install its dependencies.

```bash
cd backend
pip install -r requirements.txt
```

Create a local `.env` file containing the required configuration values. The names below are illustrative; use the exact names read by the application.

```env
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
GROQ_API_KEY=your_groq_api_key
SMTP_HOST=your_smtp_host
SMTP_PORT=your_smtp_port
SMTP_USERNAME=your_smtp_username
SMTP_PASSWORD=your_smtp_password
```

Start the backend using the actual entry point and command defined by the project. Do not assume a particular server command without checking the backend files.

## 14. API Documentation

The deployed backend API documentation can be accessed at:

[Codea7 Swagger Documentation](https://codea7.onrender.com/docs)

If the documentation page is unavailable, check whether the backend is running and whether the documentation route is enabled in its deployment configuration.

## 15. Project Demonstration

The Google Drive folder contains the Codea7 demonstration video:

[Open the Codea7 Demo Video Folder](https://drive.google.com/drive/folders/1jnB4hUc3BiWwL3_xtxAb-eVbY_uUHbyI?usp=drive_link)

The demonstration presents the application's workflow, including the user dashboards, environmental activity process, location validation, AI-assisted assessment, learning quiz, and student engagement features.

## 16. Future Enhancements

- Stronger detection of GPS spoofing and location manipulation.
- Improved image authenticity and duplicate-submission checks.
- Expanded environmental activity categories.
- More robust AI evaluation and explainability.
- Additional environmental learning resources.
- Advanced college-level analytics and reports.
- Improved mobile usability and accessibility.

## 17. Team

**Team Name:** Team Tech Jayam  
**Project Name:** Codea7 – AI-Powered Green Education Platform  
**GitHub:** [Prakash1448](https://github.com/Prakash1448)

---

**Codea7 – Learn Green. Act Green. Live Green.**
