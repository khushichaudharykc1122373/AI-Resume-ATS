# AI Resume ATS Scorer

An AI-powered web application that analyzes resumes against job descriptions and provides ATS scores, skill-gap insights, and improvement suggestions.

This project is based on an existing educational ATS Resume Scorer project. I have worked on setting up the development environment, configuring integrations, resolving runtime issues, and testing the application workflow.

## Features

- Upload resumes in PDF, DOC, and DOCX formats.
- Analyze resumes against job descriptions.
- Generate an overall ATS score.
- View category-wise scoring:
  - Formatting
  - Keywords and Skills
  - Content Quality
  - Skill Validation
  - ATS Compatibility
- Identify matched and missing job-description keywords.
- View skill validation and skill gaps.
- Generate AI-assisted resume improvement suggestions.
- Download analysis reports.
- User authentication and analysis history.

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | Streamlit |
| Backend | FastAPI |
| Programming Language | Python |
| NLP | spaCy |
| Semantic Similarity | Sentence Transformers |
| Embedding Model | all-MiniLM-L6-v2 |
| LLM Integration | Groq API |
| Configured LLM | openai/gpt-oss-120b |
| Authentication and Database | Supabase |
| PDF Report Generation | WeasyPrint, Jinja2 |

## How It Works

1. The user uploads a resume and provides a job description.
2. The backend extracts and processes resume information.
3. NLP techniques identify skills, keywords, and relevant content.
4. Semantic similarity and keyword matching help compare the resume with the job description.
5. The scoring system evaluates different resume components.
6. The application displays the ATS score, skill gaps, and improvement suggestions.

## Project Structure

```text
AI-Resume-ATS/
├── backend/
│   ├── main.py
│   ├── routes/
│   └── services/
├── frontend/
│   ├── streamlit_app.py
│   └── .streamlit/
├── jupyter notebooks/
├── requirements.txt
├── .gitignore
└── README.md
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/khushichaudharykc1122373/AI-Resume-ATS.git
cd AI-Resume-ATS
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

**Linux / GitHub Codespaces**
```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
python -m spacy download en_core_web_md
```

### 4. Configure environment variables

Create a `.env` file in the project root using the required environment variables.

Configure your own:
- Supabase URL and API credentials
- Groq API key
- Other required application settings

Never upload `.env` or real API credentials to GitHub.

The Streamlit configuration may also require `frontend/.streamlit/secrets.toml`, depending on your setup. Keep real secrets out of version control.

### 5. Start the backend

Open the first terminal:

```bash
python -m uvicorn backend.main:app --host 0.0.0.0 --port 8000 --reload
```

### 6. Start the frontend

Open a second terminal:

```bash
python -m streamlit run frontend/streamlit_app.py --server.address 0.0.0.0 --server.port 8501
```

Open the Streamlit application at:

```text
http://localhost:8501
```

## My Project Work

My work on this project has included:

- Setting up the project in GitHub Codespaces.
- Configuring the Python development environment and dependencies.
- Setting up the FastAPI backend and Streamlit frontend.
- Configuring Supabase authentication and Google OAuth.
- Troubleshooting application startup and runtime errors.
- Updating the configured Groq model to `openai/gpt-oss-120b`.
- Testing resume analysis and job-description comparison.
- Reviewing ATS scoring results, skill validation, and generated reports.

## Screenshots

Screenshots of the working application will be added here.

| Application | Screenshot |
|---|---|
| Resume Upload | `screenshots/resume-upload.png` |
| ATS Score Dashboard | `screenshots/ats-score.png` |
| Skill Validation | `screenshots/skill-validation.png` |
| Job Description Comparison | `screenshots/jd-comparison.png` |

## Limitations

- ATS scores are estimates based on the application's implemented scoring logic; they do not guarantee a particular result from commercial ATS platforms.
- Results depend on resume formatting and the quality of extracted text.
- AI-generated suggestions should be reviewed before being used.
- Some features depend on external services and valid API credentials.

## Acknowledgements

This project was developed as a learning and implementation project based on the educational **AI Resume ATS** project by **Shradha Khapra**.

I sincerely thank her for providing the learning resources and project foundation that helped me understand how to build an AI-powered ATS Resume Analyzer.

I further configured, tested, and debugged the application, including its backend setup, authentication integration, and Groq LLM configuration as part of my learning journey.

**Original project:** https://github.com/shradha-khapra/ai-resume-ats

## My Contributions

- Set up and configured the project in GitHub Codespaces.
- Configured the Python environment and project dependencies.
- Integrated Supabase authentication and Google OAuth.
- Debugged backend issues and resolved runtime errors.
- Updated the Groq LLM configuration to use `openai/gpt-oss-120b`.
- Tested resume analysis, ATS scoring, skill validation, and job description comparison.
- Created and maintained my own GitHub repository.

**Note:** The project is based on an existing educational implementation. My contributions focus on setup, configuration, debugging, testing, and understanding the application workflow.

## Author

**Khushi Chaudhary**

B.Tech Computer Science and Engineering  
Interested in Artificial Intelligence, Machine Learning, NLP, and Python.

GitHub: https://github.com/khushichaudharykc1122373required to run the app.
