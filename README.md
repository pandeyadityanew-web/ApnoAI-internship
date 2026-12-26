# ApnoAI Internship — AI/ML Track

A collection of projects and learning assignments completed as part of the ApnoAI AI/ML internship.

## Internship progress

| Task | Project | Status |
|---|---|---|
| 01 | Open the Data, Find the Patterns | Passed |
| 02 | Train Your First Model | Passed |
| 03 | AI Career Copilot — Engineer Your First LLM Product | In progress |

## Repository structure

```text
ApnoAI-internship/
├── README.md
├── .gitignore
├── task-01-data-exploration/
│   └── task-01-data-exploration.ipynb
├── task-02-model-training/
│   └── task-02-model-training.ipynb
└── task-03-careerpilot-ai/
    ├── index.html
    ├── package.json
    ├── README.md
    └── api/
        └── analyze.js
```

## Task 01 — Data Exploration

Exploratory data analysis and data cleaning using Python and Pandas. The completed notebook was submitted to ApnoAI and approved.

## Task 02 — First Machine Learning Model

Trained and evaluated Decision Tree and Random Forest classifiers on the Iris dataset. Experimented with train/test ratios and interpreted model performance using a confusion matrix. Both models achieved 100% test accuracy on the selected 80/20 split. The completed notebook was submitted to ApnoAI and approved.

## Task 03 — CareerPilot AI

An AI-powered resume-to-job-description analysis application using Google's Gemini API. It produces an estimated match score, an overall assessment, relevant strengths, keywords to review, and actionable improvements.

The application uses a Vercel serverless API endpoint so the Gemini API key can be stored as a server-side environment variable.

**Status:** Under development and testing.

## Run Task 03 locally

1. Install Node.js and the Vercel CLI.
2. Create a `.env` file in the Task 03 project directory:
   ```env
   GEMINI_API_KEY=your_api_key
   ```
3. Run `vercel dev` from that directory.
4. Open the local URL printed by Vercel.

See the Task 03 README for deployment instructions.

## Security

- Never commit `.env`, API keys, tokens, or credentials.
- Configure `GEMINI_API_KEY` in Vercel Project Settings → Environment Variables.
- The resume-match score is an AI-generated heuristic, not an official ATS score or hiring prediction.

---

Built as part of the ApnoAI AI/ML internship.
