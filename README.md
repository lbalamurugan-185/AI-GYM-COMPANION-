# 💪 AI Gym Companion
### Your AI-Powered Personal Fitness Assistant

An intelligent fitness application that helps users create personalized workout plans, interact with an AI fitness coach, and track their fitness progress. Built using Python, Streamlit, Groq AI, and Supabase.

**Live Application:** https://ai-powered-gym-companion.streamlit.app/  
**GitHub Repository:** https://github.com/lbalamurugan-185/AI-GYM-COMPANION-

---

## 📌 Project Overview

AI Gym Companion is an AI-powered fitness assistant designed to make personalized workout planning and fitness tracking easier.

The application uses Large Language Models (LLMs) through the Groq API to generate customized workout plans based on individual fitness profiles, experience levels, goals, available equipment, and physical limitations.

It also provides an AI fitness chatbot, user authentication, and progress visualization to support users throughout their fitness journey.

## ✨ Key Features

### 1. 🔐 User Authentication
- User registration and login.
- Secure authentication using Supabase.
- Individual user profiles.
- User-specific data management.

### 2. 👤 My Profile
- Create and manage personal fitness profiles.
- Enter age, gender, height, and weight.
- Select fitness goals and experience levels.
- Configure weekly training days.
- Specify available workout equipment and physical limitations.

### 3. 🏋️ AI Workout Planner
- Generate personalized workout plans using Groq AI.
- Supports Beginner, Intermediate, and Advanced fitness levels.
- Structured workout splits:
  - Push – Chest, Shoulders, and Triceps.
  - Pull – Back and Biceps.
  - Legs – Quadriceps, Hamstrings, Glutes, and Calves.
- Exercise sets, repetitions, and rest periods.
- Step-by-step exercise instructions.
- Common mistakes and alternative exercises.
- Warm-up, cooldown, recovery, and progression recommendations.
- Exercise image assets and tutorial search links.

### 4. 🤖 AI Fitness Chat
- Interactive AI-powered fitness assistant.
- Ask questions about workouts, exercises, and fitness.
- Receive contextual fitness guidance.
- Chat history maintained separately for each user session.

### 5. 📊 Progress Tracker
- Record fitness progress.
- Monitor weight and other progress metrics.
- Visualize progress through interactive charts.
- Maintain individual progress records.

### 6. 🗄️ Database Management
- Supabase authentication and PostgreSQL database.
- Store user profiles, workout plans, and progress.
- User-specific data isolation using Row Level Security (RLS).

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Frontend / UI | Streamlit |
| AI / LLM | Groq API |
| LLM Framework | LangChain |
| Authentication | Supabase Auth |
| Database | PostgreSQL (Supabase) |
| Data Processing | Pandas |
| Visualization | Plotly |
| Environment Management | Python Virtual Environment, python-dotenv |
| Version Control | Git, GitHub |
| Deployment | Streamlit Community Cloud |

---

## 🏗️ Project Architecture

```text
AI-GYM-COMPANION/
│
├── app.py
│
├── config.py
│
├── modules/
│   ├── fitness_calculator.py
│   └── workout_generator.py
│
├── llm/
│   ├── groq_client.py
│   └── prompts.py
│
├── database/
│   ├── db.py
│   └── supabase_client.py
│
├── assets/
│   └── exercises/
│
├── Application_Working_Image/
│
├── requirements.txt
├── .env.example
├── .gitignore
├── supabase_gender_migration.sql
└── README.md
```

---

## ⚙️ Installation and Setup

### Prerequisites

- Python 3.10 or later
- Git
- Groq API key
- Supabase account and project

### Step 1: Clone the Repository

```bash
git clone https://github.com/lbalamurugan-185/AI-GYM-COMPANION-.git
```

```bash
cd AI-GYM-COMPANION-
```

### Step 2: Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment.

**Windows:**

```powershell
venv\Scripts\activate
```

**macOS / Linux:**

```bash
source venv/bin/activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Configure Environment Variables

Create a `.env` file in the project root and configure the credentials required by your application.

```env
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=openai/gpt-oss-120b

SUPABASE_URL=your_supabase_project_url
SUPABASE_KEY=your_supabase_api_key
```

Use the exact Supabase variable names expected by your project's configuration files.

**Important:** Never upload your `.env` file or expose API keys in GitHub.

### Step 5: Configure Supabase

1. Create a project in Supabase.
2. Configure the PostgreSQL database.
3. Set up the required application tables:
   - `profiles`
   - `progress`
   - `workout_plans`
4. Configure Row Level Security (RLS) policies to restrict users to their own records.
5. Apply the required database migration SQL files.

### Step 6: Run the Application

```bash
python -m streamlit run app.py
```

Open the local application in your browser at:

```text
http://localhost:8501
```

---

## 🧠 AI Workout Generation Workflow

1. User registers and logs in.
2. User creates a fitness profile.
3. User selects fitness goals, experience, training days, and equipment.
4. Profile information is passed to the workout generation module.
5. LangChain constructs the prompt.
6. Groq API generates a structured workout plan in JSON format.
7. The application extracts and validates the JSON response.
8. The workout plan is displayed and saved to Supabase.
9. Users can access their saved workout plans.

---

## 🔒 Security and Data Privacy

- Supabase authentication for user access.
- User-specific database records.
- Row Level Security (RLS) policies.
- Environment variables for API credentials.
- Separate session-based chat histories for users.

---

## 🚀 Deployment

The application is deployed using **Streamlit Community Cloud**.

Live application:

https://ai-powered-gym-companion.streamlit.app/

To deploy your own version:

1. Fork or clone this repository.
2. Connect your GitHub repository to Streamlit Community Cloud.
3. Configure the required secrets.
4. Select `app.py` as the main application file.
5. Deploy the application.

---

## 📸 Application Screenshots

Explore the application's interface and features in the [`Application_Working_Image`](Application_Working_Image/) directory.

Screenshots include:

- Login and Registration
- Application Interface
- Profile Creation
- AI Workout Plan Generator
- Generated Workout Plan
- AI Fitness Chatbot
- Progress Tracker
- Progress Visualization

---

## 🔮 Future Enhancements

- Direct exercise demonstration videos.
- Curated exercise image library.
- Personalized nutrition and diet recommendations.
- Advanced fitness analytics.
- Workout history and performance comparisons.
- AI-based fitness recommendations.
- Mobile-friendly user experience.

---

## 👨‍💻 Author

**Balamurugan L.**

B.Tech – Artificial Intelligence and Data Science

- **GitHub:** https://github.com/lbalamurugan-185
- **LinkedIn:** https://www.linkedin.com/in/balamurugan-15/
- **Portfolio:** https://lbalamurugan-185.github.io/BALAMURUGAN_PORTFOLIO/

---

## ⭐ Support

If you find this project interesting or useful, please consider giving the repository a ⭐ on GitHub.

**Built with Python, AI, and a passion for fitness! 💪**
