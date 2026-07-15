# Voice-Based Concept Understanding Analyser (VBCUA)

VBCUA is an AI-powered Streamlit application that evaluates spoken answers by combining speech transcription, semantic understanding, audio fluency analytics, weighted scoring, visual feedback, and PDF report generation.

It was built as a polished final-year software engineering and AI project to demonstrate end-to-end product development: authentication, file handling, AI integration, analytics, persistence, testing, and user-facing reporting in one complete system.

## At a glance

| Area | Summary |
| --- | --- |
| Project type | Final-year AI and software engineering project |
| Primary goal | Evaluate spoken answers for concept understanding and delivery quality |
| Interface | Streamlit web application |
| AI components | Whisper, SentenceTransformers, librosa-based analytics |
| Output | Score dashboard, waveform chart, feedback insights, PDF report |
| Storage | SQLite |
| Quality layer | Input validation, session timeout, automated tests |

## Key highlights

- AI-based spoken-answer evaluation with real model integration
- Semantic comparison against a reference answer
- Audio analysis for fluency, pauses, pace, and filler words
- Weighted scoring for `Understanding`, `Fluency`, `Communication`, and `Accuracy`
- Clean dashboard with result visualisation
- PDF report export for evaluation evidence
- User authentication and persistent history
- SQLite-backed storage with foreign-key enforcement
- Safer rendering and upload validation improvements
- Automated test suite for critical modules

## Problem statement

Traditional oral assessment often depends on manual review, which can be time-consuming and inconsistent. VBCUA addresses this by providing a structured evaluation workflow that helps analyse both the content of a spoken answer and the quality of the speaker’s delivery.

## What the system does

The user uploads an audio answer, enters the expected concept name, provides an ideal reference answer, and optionally lists important concepts. The application then transcribes the response, measures conceptual similarity, analyses speaking quality, calculates a weighted score, visualises the results, and generates a downloadable PDF report.

## Workflow

```mermaid
flowchart TD
    A[User Login / Signup] --> B[Upload Audio]
    B --> C[Provide Reference Answer]
    C --> D[Whisper Transcription]
    D --> E[Semantic Analysis]
    D --> F[Audio Analysis]
    E --> G[Scoring Engine]
    F --> G[Scoring Engine]
    G --> H[Charts + Feedback]
    H --> I[PDF Report]
    G --> J[Save History in SQLite]
```

## Core features

### AI and analysis

- Local speech-to-text transcription using OpenAI Whisper
- Semantic understanding analysis with `all-MiniLM-L6-v2`
- Concept coverage detection based on expected keywords
- Audio metrics using `librosa` with WAV fallback support
- Fluency analysis using pause count, filler count, and speaking pace
- Communication scoring using audio stability and delivery features
- Final weighted scorecard with strengths, weaknesses, and suggestions

### Application features

- User login and signup with salted PBKDF2 password hashing
- Session timeout handling for inactive users
- Upload flow for `WAV`, `MP3`, `M4A`, and `OGG`
- Waveform and score visualisations
- Analysis history with previous report access
- PDF report generation for each completed analysis
- Light and dark theme support

### Reliability and hardening

- File upload validation for supported type, size, emptiness, and signature match
- HTML-safe rendering for user-derived text in the UI
- Escaped dynamic content in PDF output
- SQLite foreign-key enforcement enabled
- SQLite busy timeout configured for safer access behavior
- Expanded automated tests for major functional areas

## Scoring model

The final score is based on four dimensions:

| Metric | Meaning |
| --- | --- |
| `Understanding` | Semantic alignment with the reference answer plus concept coverage |
| `Fluency` | Pause control, speaking pace, and filler-word usage |
| `Communication` | Delivery clarity and energy stability |
| `Accuracy` | Semantic quality adjusted by concept gaps and filler-heavy output |

The scoring engine is intentionally transparent and explainable, which makes it suitable for academic demonstration. It should be presented as an intelligent heuristic evaluation system rather than a medically or institutionally validated assessment instrument.

## Technical stack

| Layer | Technology |
| --- | --- |
| Application UI | `Streamlit` |
| Speech transcription | `openai-whisper` |
| Semantic analysis | `sentence-transformers` |
| Audio analytics | `librosa`, `numpy`, `soundfile` |
| Data handling | `pandas` |
| Visualisation | `matplotlib` |
| Persistence | `SQLite` |
| Report generation | `ReportLab` |
| Testing | `pytest` |

## Project structure

```text
VBCUA_PRODUCTION/
├── app.py
├── requirements.txt
├── README.md
├── UPGRADE_NOTES.md
├── authentication/
│   ├── auth.py
│   └── user_session.py
├── database/
│   ├── db.py
│   └── vbcua.sqlite3
├── modules/
│   ├── audio_analysis.py
│   ├── scoring_engine.py
│   ├── semantic_analysis.py
│   ├── transcription.py
│   └── waveform.py
├── utils/
│   ├── config.py
│   ├── helpers.py
│   └── pdf_generator.py
├── reports/
├── tests/
└── assets/
```

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

## Test execution

```bash
python3 -m pytest -q
```

Current verified result:

```text
15 passed
```

## Security and quality improvements

The project was upgraded after evaluation feedback to improve submission quality and reliability:

- safer rendering for user-provided or dynamic text
- stricter audio upload validation
- session expiry after inactivity
- stronger database integrity settings
- broader automated test coverage
- cleaner project documentation and packaging

See `UPGRADE_NOTES.md` for a concise summary of the applied improvements.

## Storage behavior

- User accounts and analysis history are stored in `database/vbcua.sqlite3`
- Uploaded audio files are stored in `reports/uploads/`
- Generated charts and PDF reports are stored in `reports/`

## Strengths of the project

- Demonstrates applied AI in a complete working product
- Connects frontend interaction, backend logic, persistence, and reporting
- Uses modular Python structure instead of a single script-only prototype
- Includes testing, validation, and security-conscious improvements
- Easy to explain during viva, demo, and interview discussion

## Current limitations

- The scoring model is heuristic and not benchmark-calibrated on large labelled datasets
- The application is built as a single Streamlit app instead of separate frontend and API services
- SQLite is appropriate for local demonstration and academic submission, but not ideal for large-scale multi-user deployment
- Advanced features such as cloud deployment, role-based access, and model confidence calibration are not yet included

## Future improvements

- add model confidence reporting for transcription quality
- support configurable Whisper model sizes
- improve rubric-aware concept matching
- add deployment configuration and hosted demo support
- expand integration and end-to-end testing
- introduce admin analytics or evaluator dashboards

## Why this is a strong final-year project

VBCUA is not just a model demo or notebook experiment. It is a complete software product that combines AI, user management, data persistence, report generation, testing, and UI design into one cohesive workflow. That makes it suitable for final-year submission, GitHub portfolio presentation, and technical interview discussion.
