<div align="center">

# 🏋️ AI Real-Time Gym Coach

**An AI-powered fitness assistant for real-time exercise tracking, posture analysis, and workout guidance.**

<p>
  <a href="https://ai-realtime-gym-het.netlify.app/">
    <img src="https://img.shields.io/badge/Project_Website-Visit-0A7B65?style=for-the-badge&logo=netlify&logoColor=white" alt="Project Website">
  </a>
  <a href="https://ai-gym-coach-het.streamlit.app/">
    <img src="https://img.shields.io/badge/Live_App-Launch-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Live App">
  </a>
  <a href="https://github.com/HetDholariya3/AI-Realtime-GYM-Coach">
    <img src="https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub">
  </a>
</p>

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/MediaPipe-00A98F?style=flat-square&logo=google&logoColor=white" alt="MediaPipe">
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV">
  <img src="https://img.shields.io/badge/WebRTC-333333?style=flat-square&logo=webrtc&logoColor=white" alt="WebRTC">
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite">
  <img src="https://img.shields.io/badge/Groq-111111?style=flat-square&logo=groq&logoColor=white" alt="Groq">
</p>

</div>

---

## 🌐 Project Links

| Resource | Link |
|---|---|
| Project Website | [Visit Website](https://ai-realtime-gym-het.netlify.app/) |
| Live Application | [Open Streamlit App](https://ai-gym-coach-het.streamlit.app/) |
| Source Code | [GitHub Repository](https://github.com/HetDholariya3/AI-Realtime-GYM-Coach) |

## 📌 About the Project

AI Real-Time Gym Coach is an AI-powered fitness application built with Python and Streamlit. It uses computer vision and MediaPipe Pose Detection to analyze body movements during exercise.

The application tracks repetitions, evaluates exercise form, monitors workout progress, and provides AI-generated coaching feedback with voice guidance.

## ✨ Features

- **Real-Time Pose Detection:** Detects body landmarks using MediaPipe.
- **Automatic Rep Counting:** Counts exercise repetitions based on body movement.
- **Exercise Form Analysis:** Evaluates posture and provides corrective feedback.
- **Joint Angle Calculation:** Tracks relevant elbow, knee, and hip angles.
- **Workout Tracking:** Monitors repetitions, sets, duration, and progress.
- **AI Fitness Coaching:** Generates contextual feedback using the Groq API.
- **Voice Guidance:** Provides spoken workout instructions using text-to-speech.
- **Live Webcam Analysis:** Processes camera input through WebRTC.
- **Workout History:** Stores workout records using SQLite.

## 🏋️ Supported Exercises

- Squats
- Push-Ups
- Biceps Curls
- Shoulder Press
- Lunges

## 🧰 Tech Stack

| Category | Technology |
|---|---|
| Programming Language | Python |
| Frontend | Streamlit |
| Computer Vision | OpenCV |
| Pose Detection | MediaPipe |
| Real-Time Video | WebRTC |
| AI Coaching | Groq API |
| Text-to-Speech | gTTS |
| Database | SQLite |
| Deployment | Streamlit Community Cloud, Netlify |

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[User] --> B[Streamlit Interface]
    B --> C[Webcam Stream]
    C --> D[WebRTC Video Processing]
    D --> E[MediaPipe Pose Detection]
    E --> F[Exercise Analysis]
    F --> G[Rep and Set Counting]
    F --> H[Form and Angle Analysis]
    G --> I[Workout Dashboard]
    H --> I
    F --> J[AI Coaching Service]
    J --> K[Groq API]
    J --> L[Voice Feedback]
    I --> M[SQLite Database]
```

## 📊 Workout Metrics

The application can track:

- Total repetitions
- Repetitions per set
- Completed sets
- Workout duration
- Elbow angles
- Knee angles
- Hip angles
- Exercise form feedback
- Workout history

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/HetDholariya3/AI-Realtime-GYM-Coach.git
cd AI-Realtime-GYM-Coach
```

### 2. Create a Virtual Environment

**Windows:**

```bash
python -m venv venv
venv\Scripts\activate
```

**macOS / Linux:**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key
```

Keep your API key private. Do not upload your `.env` file to GitHub.

### 5. Run the Application

```bash
streamlit run main.py
```

Open the local URL displayed in your terminal and allow webcam access when prompted.

## 🔐 Privacy and Safety

- Camera access requires permission from the user.
- Keep API keys and credentials out of source control.
- Do not commit private workout records or personal information.
- This application provides fitness guidance for educational purposes and is not a replacement for a qualified fitness or medical professional.

## 👨‍💻 Developer

**Het Dholariya**

AI/ML | Computer Vision | Python

- GitHub: [@HetDholariya3](https://github.com/HetDholariya3)
- Repository: [AI-Realtime-GYM-Coach](https://github.com/HetDholariya3/AI-Realtime-GYM-Coach)

## ⭐ Support

If you find this project useful, please consider giving the repository a star ⭐.

---

<div align="center">

**Built with Python, Computer Vision, and AI.**

</div>
