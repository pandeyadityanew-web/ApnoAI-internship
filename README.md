# ApnoAI Internship — AI/ML Track

A structured repository containing the three core assignments completed as part of the **ApnoAI AI/ML Internship** track, progressing from exploratory data analysis to supervised machine learning and a full-stack LLM-powered web application.

## Internship Progress

| Task | Title | Status |
|---|---|---|
| Task 1 | Open the Data, Find the Patterns | **PASSED** |
| Task 2 | Train Your First Model | **PASSED** |
| Task 3 | AI Career Copilot — CareerPilot AI | Completed locally, deployment/submission pending |

## Technology Stack

- **Data Analysis & Visualisation:** Python, Pandas, Matplotlib, Seaborn, Jupyter Notebooks
- **Machine Learning:** scikit-learn (train/test split, Decision Tree, Random Forest, accuracy score, confusion matrix)
- **Web & AI Application (Task 3):** HTML, CSS, JavaScript, Node.js, Vercel Serverless Functions, Google Gemini API (`gemini-3.5-flash-lite`)
- **Version Control & Hosting:** Git, GitHub, Vercel

## Repository Structure

```text
ApnoAI-internship/
│
├── README.md
├── .gitignore
│
├── task-01-data-exploration/
│   └── task-01-data-exploration.ipynb
│
├── task-02-model-training/
│   └── task-02-model-training.ipynb
│
└── task-03-careerpilot-ai/
    ├── index.html
    ├── package.json
    ├── README.md
    └── api/
        └── analyze.js
```

## Task Descriptions

### Task 1 — Open the Data, Find the Patterns (`PASSED`)

Exploratory data analysis, data cleaning, Pandas, statistical analysis and visualisation on the ApnoAI Intern Activity dataset (50 records). Includes track distributions, summary statistics, correlation charts (such as hours per week vs. quiz score), and saved notebook outputs.

- Notebook: [`task-01-data-exploration/task-01-data-exploration.ipynb`](task-01-data-exploration/task-01-data-exploration.ipynb)

### Task 2 — Train Your First Model (`PASSED`)

Supervised classification on the Iris dataset (150 samples, 3 species, 4 features), covering train/test split, Decision Tree and Random Forest classifiers, model accuracy evaluation, confusion matrix visualisation, experimentation with different test sizes, and written key insights.

- Notebook: [`task-02-model-training/task-02-model-training.ipynb`](task-02-model-training/task-02-model-training.ipynb)

### Task 3 — AI Career Copilot: CareerPilot AI (`Completed locally, deployment/submission pending`)

CareerPilot AI is a Gemini-powered resume-to-job-description analyzer designed for students and recent graduates targeting internships and entry-level tech roles. It produces an estimated alignment score, overall assessment, relevant strengths, missing keywords, and prioritized actionable improvements via a structured JSON response from a serverless backend.

- Source & Docs: [`task-03-careerpilot-ai/`](task-03-careerpilot-ai/)
- Live Deployment: _Pending Vercel deployment (URL to be added once deployed)_

## Learning Outcomes

- Cleaning, summarizing, and visualizing tabular datasets with Pandas, Matplotlib, and Seaborn.
- Building and evaluating classification models with scikit-learn, interpreting confusion matrices, and comparing model families (Decision Tree vs. Random Forest).
- Designing constrained system prompts and structured JSON output schemas for LLM applications.
- Securing API keys server-side using environment variables in a Vercel serverless function.
- Organizing multi-task ML and software engineering projects cleanly with Git and GitHub.

## Setup Instructions for Task 3 (CareerPilot AI)

1. Install **Node.js (LTS)** and the **Vercel CLI**:
   ```bash
   npm install -g vercel
   ```
2. Navigate to the Task 3 directory:
   ```bash
   cd task-03-careerpilot-ai
   ```
3. Create a local `.env` file (never commit this file):
   ```env
   GEMINI_API_KEY=your_google_ai_studio_api_key
   ```
4. Start the local Vercel development server:
   ```bash
   vercel dev
   ```
5. Open the local URL printed by Vercel in your browser.

For full documentation on architecture, prompt design, deployment, and security, see [`task-03-careerpilot-ai/README.md`](task-03-careerpilot-ai/README.md).

## Security

- Never commit `.env`, API keys, tokens, or credentials.
- Configure `GEMINI_API_KEY` as a server-side environment variable in Vercel Project Settings.
- The alignment score produced by CareerPilot AI is an AI-generated heuristic, not an official ATS score or hiring prediction.

---

Built by Aditya Pandey as part of the ApnoAI AI/ML internship.
