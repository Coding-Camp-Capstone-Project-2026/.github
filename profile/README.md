<div align="center">
  <h1>🌸 Menstrual Health Companion</h1>
  <p><strong>Coding Camp Capstone Project 2026</strong></p>
  <p>A comprehensive full-stack application leveraging AI to track menstrual cycles, log daily wellness, and provide accurate, personalized predictions.</p>
</div>

---

## 📖 About The Project

This organization holds the repositories for the **Coding Camp Capstone Project 2026**. Our team has built a holistic **Menstrual Health Companion** application aimed at helping women easily track their cycles and well-being. By integrating Machine Learning alongside a modern web stack, the system is capable of learning from historical user data to predict future cycles with high confidence.

## 🏗️ System Architecture

Our project is split into three main microservices/repositories:

1. 💻 **[Frontend](https://github.com/Coding-Camp-Capstone-Project-2026/frontend)**
   - **Tech Stack**: React.js, Vite
   - **Role**: Provider of the interactive User Interface (Calendar, Dashboard, Forms).
2. ⚙️ **[Backend](https://github.com/Coding-Camp-Capstone-Project-2026/backend)**
   - **Tech Stack**: Node.js, Express, MySQL
   - **Role**: The core REST API handling user authentication, data storage, and bridging the frontend with the ML service.
3. 🧠 **[Machine Learning Service](https://github.com/Coding-Camp-Capstone-Project-2026/machinelearning)**
   - **Tech Stack**: Python, Flask, TensorFlow (LSTM)
   - **Role**: AI engine that processes historical cycles and daily logs (sleep, stress, etc.) to predict the next period date.

---

## 👥 Meet Our Team

We are a diverse team of AI Engineers, Data Scientists, and Fullstack Developers from **Coding Camp 2026**:

| ID                 | Name                        | Role                         |
| :----------------- | :-------------------------- | :--------------------------- |
| **CACC484D6Y0325** | **RIDHO BINTANG AULIA**     | 🤖 AI Engineer (Team Leader) |
| **CACC589D6Y0461** | **RIZKY RAMADHAN NASUTION** | 🤖 AI Engineer               |
| **CDCC786D6Y1445** | **M. RIZKI RIANTO**         | 📊 Data Science              |
| **CDCC001D6X0568** | **AZKIA WAHTILAFINNAHRI**   | 📊 Data Science              |
| **CFCC528D6X0125** | **NAZUA FEBRIANI**          | 💻 Fullstack Developer       |
| **CFCC528D6X0049** | **INKA TRIAMANDA**          | 💻 Fullstack Developer       |

---

## 🚀 Quick Start (Development)

To run the entire system locally, you need to clone and run each repository.

```bash
# 1. Clone all repositories
git clone https://github.com/Coding-Camp-Capstone-Project-2026/backend.git
git clone https://github.com/Coding-Camp-Capstone-Project-2026/frontend.git
git clone https://github.com/Coding-Camp-Capstone-Project-2026/machinelearning.git

# 2. Setup the Database & Backend
cd backend
npm install
npm run seed     # Seeds dummy data & creates tables
npm run dev      # Runs on port 5000

# 3. Start the ML Service (in a new terminal)
cd machinelearning
pip install -r requirements.txt
python3 app.py   # Runs on port 5001

# 4. Start the Frontend (in a new terminal)
cd frontend
npm install
npm run dev      # Runs on port 5173
```

_(Refer to each individual repository's README for detailed instructions.)_

<br />
<div align="center">
  <i>Built with ❤️ by Capstone Team 2026</i>
</div>
