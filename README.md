# FlyWest Edutech - AI Study Abroad Recommendation System 🌍🎓 (Docker + Deployment Ready)

FlyWest Edutech is a Full Stack Web Application that helps students choose the best **country, university, and course** for higher studies abroad based on their **academic score, budget, and preferred course**.

This system uses:
- **React.js** for frontend UI
- **Node.js + Express.js** for backend API
- **MongoDB Atlas** for database storage
- **Python (Pandas / scikit-learn-ready)** for AI recommendation logic
- **Docker** for deploying Node.js + Python together on Render

---

# 🚀 Features

✅ Student Profile Creation  
✅ MongoDB Cloud Storage  
✅ AI-Based Study Abroad Recommendation (Python Engine)  
✅ Analytics Dashboard with Charts  
✅ Compare Student Preferences  
✅ Modern Dark Theme UI  
✅ Docker Deployment Ready (Render + Vercel)

---

# 🛠️ Tech Stack

## Frontend
- React.js
- React Router DOM
- Axios
- Chart.js

## Backend
- Node.js
- Express.js
- MongoDB Atlas
- Mongoose

## AI Engine
- Python 3
- Pandas
- CSV Dataset based filtering

## Deployment
- Render (Docker backend)
- Vercel (React frontend)
- MongoDB Atlas (Database)

---

# 📁 Project Folder Structure
flywest-edutech-ai/
│
├── Dockerfile
├── render.yaml
├── README.md
│
├── ml-engine/
│   ├── dataset.csv
│   └── recommend.py
│
├── backend/
│   ├── package.json
│   ├── server.js
│   ├── .env
│   │
│   ├── models/
│   │   └── Profile.js
│   │
│   ├── routes/
│   │   └── profileRoutes.js
│   │
│   └── utils/
│       └── runPython.js
│
└── frontend/
    ├── package.json
    ├── vercel.json
    │
    ├── public/
    │   └── index.html
    │
    └── src/
        ├── index.js
        ├── App.js
        ├── styles.css
        │
        ├── services/
        │   └── api.js
        │
        ├── components/
        │   └── Navbar.js
        │
        └── pages/
            ├── Home.js
            ├── ProfileForm.js
            ├── Recommendations.js
            ├── Dashboard.js
            └── Compare.js

---

# ⚙️ How To Run Locally (Full Working)

## 1️⃣ Setup MongoDB Atlas

### Step 1: Create MongoDB Atlas Account
Go to:
https://www.mongodb.com/cloud/atlas

### Step 2: Create Cluster
- Choose **FREE Shared Cluster**
- Create Cluster

### Step 3: Create Database User
Go to:
- Database Access → Add New User

Example:
- Username: admin
- Password: admin123

### Step 4: Allow IP Access
Go to:
- Network Access → Add IP Address
- Add:
0.0.0.0/0

### Step 5: Get MongoDB Connection URI
Go to:
- Cluster → Connect → Drivers → Copy URI

Example:
mongodb+srv://username:password@cluster0.mongodb.net/flywest

---

## 2️⃣ Backend Setup

Go to backend folder:

```bash
cd backend
npm install

Create .env file inside backend folder:

📄 backend/.env

MONGO_URI=mongodb+srv://username:password@cluster0.mongodb.net/flywest
PORT=5000

Run backend:
npm start

Backend will run at:
http://localhost:5000

3️⃣ Frontend Setup

Go to frontend folder:
cd frontend
npm install
npm start

Frontend will run at:
http://localhost:3000

🤖 AI Recommendation System (Python ML Engine)

The AI recommendation engine uses the dataset:

📄 ml-engine/dataset.csv

and runs Python script:

📄 ml-engine/recommend.py

The backend calls the Python script automatically when profile is created.

🔥 API Endpoints
Create Student Profile + AI Recommendation

POST:
/api/profile/create

Fetch All Profiles

GET:
/api/profile/all

🐳 Docker Deployment (Render Backend)

Render cannot run Python inside Node.js directly unless Docker is used.

So this project uses Docker to deploy:

Node.js backend
Python engine
Dataset

🌐 Deploy Backend on Render (Docker)
Step 1: Push Project to GitHub

Push the full project to GitHub repository.

Step 2: Create Web Service in Render

Go to:
https://render.com/

Steps:

Click New +
Choose Web Service
Connect GitHub repo
Select repository

Step 3: Select Docker Deployment

Render will detect Dockerfile automatically.

Step 4: Add Environment Variables in Render

Go to Render dashboard → Environment Variables
| Key       | Value                             |
| --------- | --------------------------------- |
| MONGO_URI | Your MongoDB Atlas connection URI |
| PORT      | 5000                              |

Step 5: Deploy Backend

After deployment, Render provides a backend URL like:
https://flywest-backend.onrender.com

Test backend in browser:
https://flywest-backend.onrender.com/

It should show:
FlyWest Backend Running...

🌐 Deploy Frontend on Vercel
Step 1: Update API URL

Edit file:

📄 frontend/src/services/api.js

Replace localhost with Render backend URL:
baseURL: "https://flywest-backend.onrender.com/api"

Step 2: Push Updated Frontend to GitHub

Commit and push changes.

Step 3: Deploy on Vercel

Go to:
https://vercel.com/

Steps:

Click New Project
Import GitHub repo
Select frontend folder as root
Deploy

Vercel will generate URL like:
https://flywest-edutech.vercel.app

⚠️ Render Free Plan Note

Render free backend goes to sleep if inactive.
So the first request may take 30–60 seconds.

This is normal.

📸 Screenshots Guide (For College Report)

Take screenshots of these pages:

1️⃣ Home Page

URL:

/

Screenshot name:

home-page.png
2️⃣ Create Profile Page

URL:

/profile

Screenshot name:

profile-form.png

Fill sample data:

Name: John
Email: john@gmail.com
Score: 75
Budget: 30000
Course: Computer Science
Country: Canada

Click:
✅ Get AI Recommendation

Take screenshot of AI recommendations.

Screenshot name:

ai-recommendations.png

3️⃣ Dashboard Page

URL:

/dashboard

Screenshot name:

dashboard.png

Must show:

Total Students
Bar Chart
Student Records
4️⃣ Compare Page

URL:

/compare

Screenshot name:

compare-page.png

🧪 Sample Input Testing
Student 1
Score: 80
Budget: 30000
Course: Data Science

Expected:

USA / UK recommendations
Student 2
Score: 68
Budget: 18000
Course: IT

Expected:

Canada / Australia recommendations

✅ Output / Result

This system provides:

Student profile collection
Database storage
AI-based recommendations using Python dataset
Analytics visualization
Comparison module
Cloud deployment links

🔮 Future Enhancements

🚀 Add real ML algorithm (KNN / Classification)
🚀 Add Admin Login & Authentication
🚀 Add Scholarship Prediction
🚀 Add University ranking & real-time APIs
🚀 Add PDF report generation for students

👨‍💻 Developed By

Bazith K B
FlyWest Edutech Project (2026)

📌 License

This project is for educational and academic use only.

If you want, I can also send a **:contentReference[oaicite:0]{index=0}** (Abstract, Introduction, ER Diagram, DFD, Modules, Conclusion).
