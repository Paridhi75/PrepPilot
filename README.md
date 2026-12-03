# PrepPilot — AI-Powered Personalized Study Plan Generator

[![Course](https://img.shields.io/badge/Course-SCSE4041%20Prompt%20Engineering-indigo.svg)](https://www.bennett.edu.in)
[![Problem ID](https://img.shields.io/badge/Problem%20ID-C20-blue.svg)](https://www.bennett.edu.in)
[![Institution](https://img.shields.io/badge/Institution-Bennett%20University-crimson.svg)](https://www.bennett.edu.in)

PrepPilot is an AI-powered study planning application that creates personalized study timetables based on a student's subjects, exam dates, available study hours, and subject priorities. It combines prompt engineering with independent Python-based validation to reduce scheduling errors.

## Key Features

- **Four prompt versions:** Baseline (V1), Constraint-Aware (V2), Structured JSON Output (V3), and Refined Workflow (V4).
- **Constraint Validation:** Checks daily study-hour limits, exam-date cutoffs, subject coverage, weak-subject prioritization, revision, and practice coverage.
- **Personalized Timetable Generation:** Creates day-wise study plans based on student inputs.
- **Timetable Studio:** Offers themed timetable designs and poster exports.
- **Productivity Tools:** Includes a Pomodoro timer, study checklist, and progress features.
- **Multiple Export Options:** Supports PDF, PNG, CSV, JSON, Markdown, and iCalendar (`.ics`) exports.
- **Prompt Comparison:** Allows different prompt versions to be compared using the same student profile.
- **Offline Simulator:** Supports demonstrations and evaluation without a live model call.

## Prompt Engineering Workflow

The project contains four prompt iterations:

1. **V1 — Baseline:** Establishes the initial generation approach.
2. **V2 — Constraint-Aware:** Adds explicit scheduling boundaries and priorities.
3. **V3 — Structured Output:** Requests machine-readable JSON aligned with the application's data models.
4. **V4 — Refined Workflow:** Uses structured generation, a constraint critic, and conditional self-correction when validation identifies violations.

The Python validator operates independently of the language model and checks the generated timetable against the application's scheduling rules.

## Evaluation Results

Results from the latest evaluation of **10 test inputs**, comparing the baseline prompt (V1) with the refined workflow (V4):

| Metric | Prompt V1 (Baseline) | Prompt V4 (Refined Workflow) |
|---|---:|---:|
| Average Evaluation Score | 2.7/10 | 8.7/10 |
| Mean Constraint Compliance | 26.5% | 97.0% |

**Key Finding:** V4 improved the average evaluation score from 2.7/10 to 8.7/10 and mean constraint compliance from 26.5% to 97.0%.

The evaluation also exposed edge cases that still need attention, including an inverted exam date resulting in an empty plan and an empty-topic input being echoed as a placeholder.

## Project Structure

```text
prompt_pro/
├── app.py
├── requirements.txt
├── README.md
├── .env.example
├── core/
│   ├── models.py
│   ├── prompts.py
│   ├── validator.py
│   ├── generator.py
│   ├── evaluator.py
│   └── exporter.py
├── data/
│   └── benchmark_scenarios.py
├── tests/
│   ├── test_validator.py
│   └── test_prompts.py
└── docs/
    └── RESEARCH_SUMMARY.md
```

## Setup and Run

### Prerequisites

- Python 3.10 or later
- Internet access when using the live Gemini API

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Configure the API

For live Gemini generation, configure the required API key using `.env.example` as a reference.

### Run the Application

```bash
python -m streamlit run app.py
```

Open `http://localhost:8501` in your browser.

### Run Tests

```bash
python -m pytest tests/ -v
```

---

**Course:** SCSE4041 — Prompt Engineering  
**Institution:** Bennett University  
**Problem ID:** C20  
**Team ID:** PE-B13-08
