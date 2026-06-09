# AI-Interview-Preparation-Platform
PrepAI is an AI-powered mock interview platform that generates personalized interview questions from resumes and job descriptions, evaluates candidate responses using Gemini AI, and provides detailed performance analytics, feedback, and improvement recommendations.
# 🚀 PrepAI - AI Mock Interview Platform

PrepAI is a modern AI-powered interview preparation platform designed to help students and professionals improve their interview skills through personalized mock interviews, resume-based question generation, and AI-driven performance evaluation.

## ✨ Features

### 📄 Resume Analysis
- Upload resumes in PDF, DOCX, or TXT format
- Automatic text extraction and processing
- Generate interview questions based on resume content

### 🤖 AI-Powered Question Generation
- Personalized interview questions
- Role-specific technical questions
- Behavioral and situational questions
- Job description-based customization

### 🎤 Mock Interview Experience
- Interactive interview sessions
- Voice-enabled question reading
- Speech-to-text answer recording
- Real-time interview simulation

### 📊 AI Performance Evaluation
- Overall performance score
- Technical skills assessment
- Communication evaluation
- Logical thinking analysis
- Question-wise feedback

### 📈 Analytics Dashboard
- Interview history tracking
- Performance trends
- Progress monitoring
- Role-wise statistics

### 🔑 Gemini AI Integration
- Google Gemini API support
- Local API key storage
- Demo mode available without API key

---

## 🛠️ Tech Stack

### Frontend
- HTML5
- CSS3
- JavaScript
- Font Awesome

### Backend
- Python
- Flask

### Database
- SQLite

### AI & NLP
- Google Gemini API
- Resume Parsing
- Natural Language Processing

### File Processing
- PDFPlumber
- Python-DOCX

---

## 📂 Project Structure

```text
PrepAI/
│
├── app.py
├── database.py
├── interviews.db
├── requirements.txt
│
├── templates/
│   └── index.html
│
├── static/
│   ├── css/
│   ├── js/
│   ├── uploads/
│   └── images/
│
├── .env.example
└── README.md
```

---

## 🚀 Installation

### 1. Clone Repository

```bash
git clone https://github.com/yourusername/prepai.git
cd prepai
```

### 2. Create Virtual Environment

```bash
python -m venv venv
```

### Activate Environment

#### Windows

```bash
venv\Scripts\activate
```

#### Linux/Mac

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file:

```env
GEMINI_API_KEY=your_api_key_here
HOST=127.0.0.1
PORT=5000
```

---

## ▶️ Run Application

```bash
python app.py
```

Open:

```text
http://127.0.0.1:5000
```

---

## 🔥 Workflow

### Step 1
Upload Resume

### Step 2
Enter Target Job Role

### Step 3
Provide Job Description (Optional)

### Step 4
Generate AI Interview Questions

### Step 5
Answer Questions

### Step 6
Receive Detailed AI Evaluation

### Step 7
Track Progress on Dashboard

---

## 📊 Evaluation Metrics

The platform evaluates candidates across:

- Technical Knowledge
- Communication Skills
- Problem Solving Ability
- Interview Structure
- Overall Performance

---

## 🎯 Use Cases

- Placement Preparation
- Campus Recruitment Training
- Technical Interview Practice
- Software Engineering Roles
- Data Science Interviews
- AI/ML Interview Preparation
- Career Development

---

## 🔒 Security Features

- Local API key storage
- Secure file uploads
- Input validation
- File type restrictions
- Protected database operations

---

## 📸 Screenshots

### Dashboard
Track interview performance and analytics.

### Interview Session
Interactive AI-powered interview environment.

### Evaluation Report
Detailed scorecards and feedback.

---

## 🌟 Future Enhancements

- Video Interview Analysis
- Emotion Detection
- ATS Resume Scoring
- Personalized Learning Roadmaps
- Multi-Language Support
- Real-Time AI Interviewer
- Cloud Deployment

---

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository
2. Create a feature branch

```bash
git checkout -b feature-name
```

3. Commit changes

```bash
git commit -m "Added new feature"
```

4. Push changes

```bash
git push origin feature-name
```

5. Create Pull Request

---

## 👨‍💻 Author

**Devendra Rakesh Vajrapu**

AI & Data Science Student | Full Stack Developer | AI Enthusiast

---

## ⭐ Support

If you found this project useful, please consider giving it a ⭐ on GitHub.

---

## License

This project is licensed under the MIT License.
