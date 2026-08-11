# 🧠 SWITCH.ED — Switching Education. Switching Intelligence.

An AI-powered adaptive learning platform that generates a personalised **Learning DNA** for every student — adjusting content, pacing, and difficulty in real time based on demonstrated mastery, fatigue signals, and cognitive load.

## 🌍 Live Demo
> https://dff1880d-d7ac-46df-a3ca-6c72b5fe4dd4.lovable.app

## 🎯 The Problem

Traditional classrooms move at one speed for every student. A student who has already mastered a concept sits through the same lesson as someone who hasn't. A student struggling with foundational gaps is pushed ahead anyway. SWITCH.ED fixes this.

## 🚀 What It Does

- **Learning DNA** — A dynamic profile per student mapping mastery levels, learning velocity, preferred content types, and fatigue patterns
- **Adaptive Content Engine** — Questions, difficulty, and pacing adjust in real time using Item Response Theory (IRT)
- **Bayesian Knowledge Tracing** — Probabilistic model estimating a student's true knowledge state, accounting for lucky guesses and careless mistakes
- **ZPD Alignment** — Content is always served just beyond the student's current comfort zone (Vygotsky's framework)
- **Fatigue Detection** — Monitors response patterns to detect cognitive overload before performance degrades
- **Concept Mastery Graph** — Visual mastery map across topics, colour-coded by confidence level

## 👥 Role-Based Dashboards

| Role | Capabilities |
|---|---|
| **Student** | Personal Learning DNA, practice sessions, mastery tracker, confidence trend |
| **Teacher** | Class-wide mastery overview, at-risk student alerts, concept gap analysis |
| **Admin** | Platform analytics, user management, content configuration |

## 🗂️ Project Structure

```
switched/
├── src/
│   ├── components/
│   │   ├── ConceptMasteryGraph.tsx   # Visual mastery map per concept
│   │   ├── LearningDNACard.tsx       # Student's personalised learning profile
│   │   └── FatigueAlert.tsx          # Cognitive load detection + alert
│   ├── data/
│   │   └── mockData.ts               # Sample student/concept data with BKT params
│   ├── lib/
│   │   └── adaptiveEngine.ts         # IRT + BKT + ZPD math implementation
│   └── pages/
│       ├── Home.tsx                  # Landing page
│       ├── StudentDashboard.tsx      # Adaptive learning hub
│       ├── TeacherDashboard.tsx      # Class analytics
│       ├── MasteryPage.tsx           # Per-concept mastery deep dive
│       ├── PracticePage.tsx          # Adaptive practice session
│       └── AdminPanel.tsx            # Platform administration
├── package.json
└── tailwind.config.ts
```

## 🔬 Research Foundation

### Item Response Theory (IRT)
Models the probability of a correct response as a function of student ability and item difficulty. Getting a hard question right reveals more than getting an easy one right.

### Bayesian Knowledge Tracing (BKT)
A Hidden Markov Model tracking latent knowledge state over time using four parameters: P(L₀), P(T), P(G), P(S).

### Vygotsky's Zone of Proximal Development (ZPD)
Content difficulty is calibrated to remain in the ZPD — the range between what a student can do independently and what they can do with guidance.

## 🛠️ Tech Stack

- **Framework:** React 18 + TypeScript
- **Build:** Vite
- **Styling:** Tailwind CSS + shadcn/ui
- **Charts:** Recharts
- **Animation:** Framer Motion
- **Routing:** React Router

## 🏃 Running Locally

```bash
git clone https://github.com/YOUR_USERNAME/switched.git
cd switched
npm install
npm run dev
```

## 🏆 Recognition

- 🥇 1st Place — Techfest 2K26
- 🥇 1st Place — KAHE National Hackathon

## 🗺️ Roadmap

- [ ] Live BKT parameter estimation from student response streams
- [ ] LLM-generated explanation variants per concept + mastery level
- [ ] Spaced repetition scheduler with mastery decay model
- [ ] IEEE paper: *Adaptive Learning via IRT + BKT fusion in K-12 EdTech*

## 📄 License

MIT
