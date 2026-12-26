# 🚀 SkillMatch AI

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Streamlit-Frontend-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white"/>
  <img src="https://img.shields.io/badge/GPT--OSS--120B-Groq-orange?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/ReportLab-PDF%20Generation-red?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Generative%20AI-Resume%20Optimization-success?style=for-the-badge"/>
</p>

> **AI-Powered Résumé Tailoring & Job-Specific PDF Generation**

🌐 **[Live Demo](https://skill-matcher-ai.streamlit.app/)** — public interface verified on 26 December 2026; real-provider generation remains unverified.

---

# 📖 Overview

SkillMatch AI is a Streamlit prototype that transforms supplied experience into a role-relevant résumé draft using a configurable Groq model. It helps applicants review how their existing experience can be expressed against the target job description. The reviewed draft can be exported as a ReportLab PDF.

It does not independently verify résumé facts, calculate a validated ATS score or guarantee interviews or hiring outcomes.

---

# 🎯 Features

## 📄 Résumé Draft Generation

Generate a role-relevant draft based on experience supplied by the applicant.

## 🤖 AI Résumé Rewriting

Improve wording, organization and alignment while instructing the model not to invent skills, metrics or experience.

## 💼 Job Description Optimization

Use a target job description to suggest relevant phrasing and highlight supported qualifications.

## 📑 Professional PDF Export

Review the result and generate a ReportLab PDF in memory, with no claim of independently verified ATS compatibility.

---

# 🏗 Workflow

```text
Applicant Information
        │
        ▼
Supplied Experience + Target Job Description
        │
        ▼
Groq GPT-OSS Résumé Draft
        │
        ▼
Human Review of All Claims
        │
        ▼
In-Memory ReportLab PDF Export
```

1. Enter supported experience and a target job description.
2. Generate a role-relevant draft with a configurable Groq model.
3. Review every claim; the prompt instructs the model not to invent experience, skills or metrics.
4. Export a PDF generated in memory.

The application does not implement a validated ATS score, guarantee a hiring outcome, or independently verify résumé facts.

---

# 📸 Application Preview

### Resume Builder Dashboard

![Dashboard](screenshots/dashboard.png)

This screenshot illustrates an earlier interface version.

---

# ⚙️ Technology Stack

| Component | Technology |
| --- | --- |
| Language | Python |
| Frontend | Streamlit |
| Model | Groq, GPT-OSS 120B by default |
| PDF generation | ReportLab |
| Configuration | Environment variables / Streamlit secrets |

---

# 🚀 Getting Started

### Clone the Repository & Install Dependencies

```bash
git clone https://github.com/imarpitajaiswal/Skill-Matcher-AI.git
cd Skill-Matcher-AI
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### Configure Environment Variables

Set GROQ_API_KEY in an ignored local .env or Streamlit secrets. Optional GROQ_MODEL defaults to openai/gpt-oss-120b.

### Run the Application

```bash
streamlit run app.py
```

Use synthetic or non-sensitive résumé content. The experience text and job description are transmitted to the AI provider. Review every generated statement before applying. Configure access and usage limits before public live inference.

---

# 💡 Use Cases

- Tailor supplied experience to a particular job description.
- Review wording and skills alignment before applying.
- Explore LLM-assisted document generation with synthetic or non-sensitive details.

---

# ✨ Highlights

- Configurable Groq model.
- Structured résumé generation and user review.
- In-memory PDF generation.
- Explicit privacy notice and no validated ATS or hiring score claims.

---

# 🔮 Future Enhancements

- Real-provider end-to-end verification.
- Access and usage limits for public inference.
- Document quality evaluation and improved review workflow.

---

# 👩‍💻 Author

## Arpita Jaiswal

AI/ML Engineer • Generative AI • Agentic AI • RAG

### Connect

- 🌐 [Portfolio](https://arpita-portfolio-puce.vercel.app/)
- 💻 [GitHub](https://github.com/imarpitajaiswal)
- 💼 [LinkedIn](https://www.linkedin.com/in/imarpitajaiswal/)
- ✍️ [Medium](https://medium.com/@imarpitajaiswal)
- 𝕏 [X](https://x.com/imarpitajaiswal)
