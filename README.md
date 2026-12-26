# Skill Matcher AI

A Streamlit prototype for tailoring résumé text to a target job description with Groq and exporting the reviewed draft as a ReportLab PDF.

[Deployment URL](https://skill-matcher-ai.streamlit.app/) (public access and live provider behavior require verification).

## Workflow

1. Enter supported experience and a target job description.
2. Generate a role-relevant draft with a configurable Groq model.
3. Review every claim; the prompt instructs the model not to invent experience, skills or metrics.
4. Export a PDF generated in memory.

The application does not implement a validated ATS score, guarantee a hiring outcome, or independently verify résumé facts.

## Setup

```bash
git clone https://github.com/imarpitajaiswal/Skill-Matcher-AI.git
cd Skill-Matcher-AI
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

Set GROQ_API_KEY in an ignored local .env or Streamlit secrets. Optional GROQ_MODEL defaults to openai/gpt-oss-120b.

Use synthetic or non-sensitive résumé content. The experience text and job description are transmitted to the AI provider. Review every generated statement before applying. Configure access and usage limits before public live inference.

## Preview

![Dashboard](screenshots/dashboard.png)

The screenshot shows an earlier interface version. Current real-provider behavior and browser deployment require verification.
