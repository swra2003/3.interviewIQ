This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) (or [oxc](https://oxc.rs) when used in [rolldown-vite](https://vite.dev/guide/rolldown)) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.

InterviewIQ.AI

An AI-powered smart interview preparation platform that helps you practice real interview scenarios, improve communication skills, build technical depth, and gain professional confidence.

# 1. Project Description

InterviewIQ.AI is a web application that simulates a real interview experience using AI. The user selects a role and experience level, optionally uploads a resume, chooses an interview mode (HR or Technical), and then answers a series of AI-generated questions — by typing or by speaking — under a timer, just like a real interview.

After the interview, the platform evaluates the answers and gives performance insights so the user knows exactly where to improve.

Why this project? Most candidates fail interviews not because they lack skills, but because they lack practice under realistic pressure. InterviewIQ.AI provides that practice anytime, for any role — from Software Developer to Chef.

# ✨ 2. Features and Functionality
Feature - Description
 1) Role & Experience Selection	Choose a job role and experience level; AI adapts question difficulty accordingly.
2) Resume Analysis	Upload a resume and the AI extracts projects and skills, then tailors questions to them.
3) HR Interview Mode	Behavioral and communication-based evaluation.
4) Technical Mode	Deep technical questioning based on the selected role.
5) Smart Voice Interview	AI avatar asks questions aloud; answer by voice (speech-to-text) or by typing.
6) Timer-Based Simulation	Each question has a countdown (e.g., 60s) to create real interview pressure.
7) Adaptive Follow-up Questions	Dynamic questions generated based on the user's previous answers.
8) AI Answer Evaluation	Every answer is scored and reviewed by AI.
9) Confidence Detection	Basic tone and voice analysis insights.
10) Performance Analytics	Review results and improvement areas after the interview.
11)Interview History	View past interviews and track progress over time.
12) Credits System	Unlock premium interview sessions using credits.
    
# 3. Technologies Used
 * Frontend

React – UI library
Vite (v7) – fast build tool with HMR
ESLint – code quality and linting
CSS – custom styling (App.css, index.css)
Web Speech API – voice input / speech recognition

* Backend / AI (update to match your implementation)

Node.js + Express
MongoDB
AI / LLM API for question generation and answer evaluation

* Tools

Git & GitHub – version control
VS Code with CodeZero (Code0) – AI-assisted development
GitHub Copilot – inline code assistance

# 💻 Tech Stack:
• React.js
• Node.js
• Express.js
• MongoDB
• Firebase Google Authentication
• Razorpay Integration
• Framer Motion
• Render Deployment

# 4. Application Architecture
┌──────────────────────────────────────────────────────────┐
│                      CLIENT (React + Vite)                │
│                                                           │
│  Landing Page → Interview Setup → AI Smart Interview      │
│                         │              │                  │
│                  Resume Upload   Voice / Text Answer      │
│                                  Timer + AI Avatar        │
└───────────────────────────┬──────────────────────────────┘
                            │ REST API (HTTP / JSON)
┌───────────────────────────▼──────────────────────────────┐
│                       SERVER (Node.js)                    │
│                                                           │
│  Auth & Credits  │  Resume Analyzer  │  Interview Engine  │
│                                                           │
└───────────────┬───────────────────────────┬──────────────┘
                │                           │
        ┌───────▼───────┐           ┌───────▼────────┐
        │   Database    │           │    AI / LLM    │
        │ (users, credits│          │ (questions,    │
        │  history)     │           │  evaluation)   │
        └───────────────┘           └────────────────┘
Flow:

User picks role, experience, and interview mode (HR / Technical) and optionally uploads a resume.
The resume is analyzed to extract skills and projects.
The AI generates 5 questions tailored to the role, mode, and resume.
User answers each question (voice or text) within the time limit.
Answers are evaluated by AI and results are saved to history.

# Project Structure
3.interviewIQ/
├── client/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── App.css
│   │   ├── index.css
│   │   └── main.jsx
│   ├── index.html
│   ├── vite.config.js
│   ├── eslint.config.js
│   └── package.json
├── screenshots/
└── README.md

# 6. Running the Application

Start the frontend (development mode)
 # ** Deployed uesing Render **
bash
cd client
npm run dev

The app will be available at 👉 http://localhost:5173

Other useful commands

bash
npm run build     # Create a production build
npm run preview   # Preview the production build locally
npm run lint      # Run ESLint 

# AI Development Experience — Using CodeZero (Code0)

I built InterviewIQ.AI with CodeZero (Code0) as my AI development partner inside VS Code. Instead of writing every line from scratch, I described what I wanted in plain language and used Code0 to generate, refine, and debug code, which let me focus on the product idea and user experience.

How Code0 helped overall:

Faster development – turned feature ideas into working React components in minutes.
Better learning – explained unfamiliar code and concepts while I built.
Quicker debugging – helped trace errors from the terminal and browser console.
Consistent quality – suggested cleaner structure, naming, and styling.

<img width="1306" height="542" alt="Screenshot 2026-12-21 002044" src="https://github.com/user-attachments/assets/d6f950bb-72e6-4d78-8f0b-373a67230d58" />

<img width="1867" height="966" alt="Screenshot 2026-12-21 001655" src="https://github.com/user-attachments/assets/669b816e-1f66-4f1c-8103-a85ce5ae8926" />

<img width="1076" height="717" alt="Screenshot 2026-12-21 002139" src="https://github.com/user-attachments/assets/43c404ed-d13e-4d9f-81bc-8ddc494e9657" />

<img width="1197" height="800" alt="Screenshot 2026-12-21 002228" src="https://github.com/user-attachments/assets/842af790-ccdb-41d1-b2d3-f169cbe34ff5" />
<img width="1197" height="800" alt="Screenshot 2026-12-21 002228" src="https://github.com/user-attachments/assets/9c931b49-61ec-4cb9-992f-fb75a568df21" />





# 9. Specific Tasks Where I Used Code0
Project scaffolding & setup – Generated the initial React + Vite structure, configured vite.config.js and ESLint, and resolved dependency re-optimization warnings during setup.
Building the UI – Created the landing page ("Practice Interviews with AI Intelligence"), the "Multiple Interview Modes" cards section, and the Interview Setup form with consistent green-themed styling.
Voice interview & timer logic – Implemented the AI Smart Interview screen: speech-to-text microphone input, the per-question countdown timer, the question counter (e.g., 1 of 5), and the Submit Answer flow.
Resume analysis & question generation – Designed the prompts and logic that extract skills/projects from a resume and generate role-specific HR/Technical questions with adaptive follow-ups.
Debugging & Git/GitHub workflow – Fixed runtime and rendering errors, and used Code0 to help with committing, syncing, and publishing the project to GitHub, plus writing this documentation.
 Future Improvements
Detailed final report with per-question feedback and scoring charts
More interview modes (System Design, Aptitude, Managerial)
Multi-language support (including Hinglish voice recognition)
Payment gateway integration for the credits system
Mobile-responsive and PWA support
 License

This project is licensed under the MIT License.

# 👤 Author

swra2003 — GitHub Profile

