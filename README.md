# UTM AI Teaching Assistant — Offline Prototype (No Installation)

This deliverable is a **single-file, offline web prototype** that demonstrates the required UI flow and core logic **without installing any plugins, servers, or external software**.

It was designed to be evaluated easily: **download → double-click → run**.

---

## 1. Requirements Covered

This prototype includes the following functional modules:

- **Authentication** (demo login)
- **Dashboard**
  - GPA (mock)
  - Weak-topic preview
  - Quick navigation
- **Weakness Analysis**
  - List of weak topics derived from scores (rule-based)
  - Course filter
  - Severity levels (High/Medium/Low)
  - Clickable topics → Topic Detail
- **Topic Detail**
  - Trend view (list representation in prototype)
  - Common error patterns (demo)
  - Recommended resources for the topic
  - “Ask Tutor” shortcut to Chatbot (auto-sends a question)
- **Personalized Study Plan**
  - Generated only when weak topics exist (rule-based)
  - Task checklist with progress tracking
  - Plan regeneration and reset
- **AI Chatbot**
  - Simple dialogue covering:
    - weak topics
    - study plan
    - resource recommendations (by topic name)
  - Supports auto-question from Topic Detail page

---

## 2. How to Run (Zero Installation)

### Option A: Double-click (Recommended)
1. Locate the file:  
   `utm_ai_teaching_assistant_prototype.html`
2. Double-click to open it in a browser (Chrome / Edge / Firefox).
3. The app starts at the login page.

No extra software is needed.

---

## 3. Usage Guide (User Workflow)

### Step 1 — Login
- Enter any username/password (demo mode).
- Click **Log in**.

### Step 2 — Dashboard
From Dashboard you can:
- Click **View Weak Topics** → go to Weakness Analysis
- Click **Generate Study Plan** → go to Study Plan
- Click **Ask AI Tutor** → go to Chatbot

### Step 3 — Weakness Analysis
- Use the **course filter** to narrow results.
- Click a weak-topic row to open **Topic Detail**.

### Step 4 — Topic Detail
- Review:
  - Trend (list view)
  - Common error patterns (demo)
  - Recommended resources
- Click **Ask Tutor**:
  - This will open Chatbot and **auto-send** a question about the current topic.

### Step 5 — Study Plan
- The system sets:
  - `NeedStudyPlan(S) = TRUE` if weak topics exist
- Select plan days (3/5/7/10/14).
- Tick tasks to mark completion.
- Progress is shown at the top of the plan timeline.

### Step 6 — Chatbot
Try messages such as:
- `weak topics`
- `study plan`
- `recommend ML_Regression resources`

The chatbot replies using simple rule/intent matching based on the same underlying data.

---

## 4. Knowledge Rules Implemented (Rule-based Core)

The prototype implements the following logic in JavaScript:

1. **Weak topic inference**
   - If a score is below a threshold, the topic is considered weak.
   - `LowScore(x) ∧ Score(S,T,x) → WeakTopic(S,T)`

2. **Study plan necessity**
   - If there exists any weak topic for the student, a study plan is needed.
   - `∃T WeakTopic(S,T) → NeedStudyPlan(S)`

3. **Resource recommendation**
   - Recommended resources are linked to topics.
   - `WeakTopic(S,T) → RecommendResource(T)`

---

## 5. Data & Storage Notes

- This is an offline prototype, so it stores demo data and user session locally using:
  - `localStorage`
- Your browser will remember:
  - login session (until you logout)
  - checklist progress in the study plan
  - chat history

To reset the prototype completely:
- Clear browser site data / localStorage for the file
  - or open in an incognito window

---

## 6. Limitations (Prototype Scope)

- This is **not** a production system.
- No real backend or model API is used.
- “Trend” is displayed as a list (not a chart) to keep it dependency-free.
- Authentication is demo-only.

---

## 7. Files Included

- `utm_ai_teaching_assistant_prototype.html` — the entire working prototype
- `README.md` — this user manual

---

## 8. Troubleshooting

### The page looks blank
- Make sure you open the `.html` file directly (double-click).
- Try another browser (Chrome / Edge).
- Ensure JavaScript is enabled.

### I want to reset all progress
- Clear browser storage (localStorage) for the opened page/file, or use an incognito window.

---

## 9. Suggested Demo Script (For Presentation)

1. Login (any credentials).
2. Dashboard → open Weakness Analysis.
3. Click the weakest topic → Topic Detail.
4. Click “Ask Tutor” → Chatbot auto-sends a question.
5. Open Study Plan → tick tasks and show progress.
6. Return to Dashboard.

---
