# AI-Powered Personalized Learning & Doubt Solving System

An adaptive learning platform for computer science students. It finds the topics a student is weak in, recommends what to study next, and gives them an AI tutor that already knows where they are struggling.

**FastAPI · PostgreSQL · MongoDB · React + TypeScript · scikit-learn · Google Gemini**

![Student dashboard showing weak topics, average score and exam readiness](docs/screenshots/dashboard.jpg)

| Practice quiz with the student's weak-topic context | Performance analytics by topic |
|---|---|
| ![Practice quiz](docs/screenshots/quiz.jpg) | ![Performance analytics](docs/screenshots/analytics.jpg) |

*Screenshots are from a local run with a demo student account.*

## What it does

- **Weak-topic detection:** after every quiz, a Random Forest model labels the topic Weak, Moderate or Strong and gives the reasons, such as low accuracy or a weak prerequisite.
- **AI tutor:** answers doubts with Gemini, using the student's own performance as context.
- **Quizzes:** uses a bank of 409 questions first, and asks Gemini for new ones only when the bank does not have enough.
- **Knowledge graph:** 233 topic relationships in NetworkX, used to find the prerequisites a student is missing.
- **Recommendations:** ranks learning resources with TF-IDF, cosine similarity and popularity.
- **Three roles:** separate areas for students, instructors and admins.

## How the AI tutor works

```mermaid
flowchart LR
    Q[Student question] --> C[Build context]
    P[(PostgreSQL:<br/>weak topics, recent quiz)] --> C
    K[Knowledge graph:<br/>missing prerequisites] --> C
    R[Recommendations] --> C
    H[Last 10 messages] --> C
    C --> G[Gemini model]
    G -. on failure .-> F[Fallback model]
    G --> A[Answer]
    F --> A
    A --> L[(Log: model, tokens,<br/>latency, status)]
```

The context goes into the system prompt, so the tutor can adjust its explanation to what each student already knows. Every model call is logged, so usage and failures can be checked later.

Code: [`backend/services/ai_tutor.py`](backend/services/ai_tutor.py), [`ml/services/llm_service.py`](ml/services/llm_service.py)

## Weak-topic model

| | |
|---|---|
| Model | Random Forest, 200 trees, max depth 12, balanced class weights |
| Features | 13, including quiz accuracy, recent accuracy, prerequisite mastery and time per question |
| Data | 4,000 synthetic records from 600 simulated students |
| Split | 3,200 training rows, 800 test rows |
| Test accuracy | About 96–97% |

**How to read that number:** the labels come from the formula that generates the synthetic data, so the score shows the model learned that formula. It does not show how well it would do with real students, which needs real usage data.

<img src="ml/evaluation/confusion_matrix.png" alt="Confusion matrix of the weak-topic model" width="420">

Code: [`ml/training/train_model.py`](ml/training/train_model.py)

## Tech stack

| Part | Tools |
|---|---|
| Backend | Python, FastAPI, SQLAlchemy |
| Frontend | React, TypeScript, Vite, Tailwind CSS, Recharts |
| Databases | PostgreSQL for users, topics and quizzes; MongoDB for chat history and logs |
| AI and ML | Google Gemini, scikit-learn, NetworkX |
| Security | JWT login, bcrypt password hashing, role checks, rate limits on login, chat and quizzes |

## Run it locally

You need Python 3.11, Node.js, PostgreSQL and MongoDB.

**1. Install the backend**

```bash
git clone https://github.com/krish-2195/AI-Powered-Personalized-Learning-Doubt-Solving-System.git
cd AI-Powered-Personalized-Learning-Doubt-Solving-System
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

**2. Create a file named `.env` in the project root**

```env
SECRET_KEY=any-long-random-string
POSTGRES_PASSWORD=your-postgres-password
GEMINI_API_KEY=your-gemini-key
```

The app connects to PostgreSQL as user `postgres` on port 5432, and to MongoDB on port 27017. Without a Gemini key the app still runs and quizzes come from the question bank, but the tutor cannot answer.

**3. Create the database, load the data and train the model**

```bash
createdb -U postgres -h localhost learning_platform
python ml/scripts/seed_question_bank.py
python ml/scripts/seed_content.py
python ml/training/train_model.py
```

**4. Start the backend**

```bash
uvicorn backend.main:app --port 8000
```

**5. Start the frontend in a second terminal**

```bash
mkdir -p frontend/src/lib
git show origin/karan-fixes:src/lib/api.ts > frontend/src/lib/api.ts
cd frontend
npm ci
npm run dev
```

The first two lines fetch the small API client file, which is currently only on the `karan-fixes` branch.

The app opens at http://localhost:3000 and the API docs are at http://localhost:8000/docs.

New accounts need email verification. If no email service is set up, the backend prints the verification token in its log; open `http://localhost:3000/verify-email?token=<token>` to finish.

## Tests

With the databases running:

```bash
python -m pytest tests/e2e
```

These cover the main student, instructor and admin journeys.

## Limitations and next steps

- The model is trained on synthetic data and needs real student data.
- The tutor uses the student's performance as context, but does not search course material yet. Next: retrieval (RAG) over the learning resources, with sources shown in answers.
- Tutor answers are not scored automatically yet. Next: a fixed set of test questions to measure answer quality.
- It runs locally and is not deployed yet.

## Who built it

- **[Krish Patel](https://github.com/krish-2195):** main developer, across the backend, database, machine learning, AI tutor and frontend.
- **[Karan Patel](https://github.com/KaranPatel001):** contributor: the frontend redesign, video learning features and the streak system.
