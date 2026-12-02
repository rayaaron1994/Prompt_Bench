
# Prompt Bench

**Multi-model AI evaluation, synthesis, and quality assurance.**

Prompt Bench is an AI evaluation application that
compares responses across multiple language models,
scores them against a structured rubric, and synthesizes
a final response with an additional quality check.

![Prompt Bench](promptbench.png)

## Overview

AI-generated responses vary in accuracy, relevance,
completeness, and clarity. Prompt Bench applies a
structured quality assurance workflow to evaluate
these differences before delivering a final answer.

## How It Works

| Stage | Function |
|---|---|
| Generate | OpenAI, Claude, and Gemini respond independently. |
| Evaluate | Responses are judged anonymously. |
| Score | Outputs are rated across five quality dimensions. |
| Synthesize | The strongest contributions are combined. |
| Validate | Final QA checks the synthesized response. |
| Revise | Responses undergo revision when necessary. |
| Log | Results are recorded for performance analysis. |

## Evaluation Rubric

Each response is evaluated across five dimensions:

- Factual Accuracy
- Completeness
- Relevance
- Tone
- Clarity

Provider identities are concealed during evaluation
to reduce provider-related judging bias and stored
separately for subsequent analysis.

## Key Features

- Multi-model response generation
- Blind evaluation and structured scoring
- Rule-based tie handling
- Multi-agent response synthesis
- Automated quality checks and revisions
- Provider retry and fallback handling
- Analytics-ready run logging
- Interactive Streamlit interface

## Technology Stack

- Python
- Streamlit
- OpenAI API
- Anthropic API
- Google Gemini API
- CSV-based logging

## Project Structure

| File | Responsibility |
|---|---|
| `app.py` | Application interface |
| `generators.py` | Model response generation |
| `qa_engine.py` | Response evaluation and scoring |
| `synthesis_engine.py` | Response synthesis |
| `final_qa.py` | Final validation and revision |
| `run_logger.py` | Performance logging |
| `JUDGE_RUBRIC.md` | Evaluation standards |

## Getting Started

Clone the repository:

```bash
git clone https://github.com/rayaaron1994/Prompt_Bench.git
cd Prompt_Bench
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure the required provider API credentials,
then launch the application:

```bash
streamlit run app.py
```

## Project Motivation

My professional background in AI quality assurance
inspired me to explore how structured evaluation
processes could be applied directly to AI-generated
responses.

Rather than automatically trusting a single model,
Prompt Bench treats AI outputs as something that
should be tested, compared, and validated.

The project combines AI evaluation, prompt engineering,
workflow automation, and performance analytics within
a single application.

## Future Development

- Historical model performance dashboards
- Evaluation across multiple prompt categories
- Token usage and cost tracking
- Human evaluation and feedback integration

## Author

Aaron Ray

AI Quality Assurance | Applied AI | Business Intelligence

[LinkedIn](https://linkedin.com/in/aaronray94)
