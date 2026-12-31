# Alumnx Agent 🤖

**Your AI-powered career and alumni assistant.**

Alumnx Agent is an AI-powered conversational assistant designed to help students, graduates, and job seekers with career guidance, resume assistance, and job-related queries through a simple WhatsApp-style chat interface.

## ✨ Features

- **AI Chat Assistant:** Interact with an AI assistant through a familiar messaging interface.
- **Career Guidance:** Get assistance with career planning, skills, and job searches.
- **Resume Assistance:** Upload and analyze resumes for career-related insights.
- **Conversational Experience:** Interact with the assistant through chat.
- **Admin Dashboard:** Monitor conversations, usage, feedback, and token costs.
- **AI-Powered Responses:** Uses Google's Gemini API to generate intelligent responses.

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| Backend | Python, FastAPI |
| Frontend | HTML, CSS, JavaScript |
| AI Model | Google Gemini API |
| Database | SQLite |
| Document Processing | PyPDF, python-docx |
| Deployment | Vercel |

## 📁 Project Structure

```text
alumnx-agent/
│
├── app.py
├── index.html
├── kb.md
├── requirements.txt
├── settings.json
│
└── static/
    └── dashboard.html
```

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/mahmoodshariff123/alumnx-agent.git
cd alumnx-agent
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it:

**Windows**
```bash
venv\Scripts\activate
```

**macOS / Linux**
```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the project root:

```env
GEMINI_API_KEY=your_gemini_api_key
MODEL=gemini-3.1-flash-lite
DB=app.db
```

Replace `your_gemini_api_key` with your own Google Gemini API key.

**Important:** Never commit your `.env` file or expose your API key publicly.

### 5. Run the application

```bash
uvicorn app:app --reload
```

Open:

- Main application: http://127.0.0.1:8000/
- Dashboard: http://127.0.0.1:8000/dashboard

## ⚙️ Configuration

The application uses environment variables for configuration.

| Variable | Description |
|---|---|
| `GEMINI_API_KEY` | Google Gemini API key |
| `MODEL` | Gemini model used for AI responses |
| `DB` | SQLite database path |

## 🌐 Deployment

The application can be deployed using Vercel.

Configure the required environment variables in your Vercel project settings before deploying.

## 🔮 Future Improvements

- Personalized career recommendations.
- Alumni networking and mentorship.
- Advanced resume-job matching.
- Job application tracking.
- Improved conversational memory.
- Additional AI-powered career tools.

## 👨‍💻 Author

**Roddam Mahmood Shariff**

GitHub: [@mahmoodshariff123](https://github.com/mahmoodshariff123)

---

*Alumnx Agent — Connecting talent, opportunities, and intelligent career assistance.*
