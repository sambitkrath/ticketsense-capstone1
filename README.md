# TicketSense – Capstone 1

## Project Overview

TicketSense is an LLM-powered customer support order desk for Kartly, developed as part of the AI Forward Deployed Engineering Capstone 1.

## Technologies Used

- Python
- Google Colab
- Groq API
- GPT-OSS-20B and GPT-OSS-120B
- Pydantic
- FastAPI
- AsyncIO
- ReAct Agent

## How to Run

1. Open `ReferenceNotebookForProject.ipynb` in Google Colab.
2. Configure `GROQ_API_KEY` in Colab Secrets.
3. Select Runtime → Restart session and run all.

## Evaluation Results

- Intent accuracy: 96.7%
- Agent action accuracy: 62.5%
- Unverified facts sent: 0
- Policy violations: 0
- FastAPI tests: 5/5 passed.

## Security

API keys are stored securely in Google Colab Secrets and are not included in this repository.
