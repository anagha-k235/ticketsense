
# TicketSense – MINI-CAPSTONE 1

## Project Overview

TicketSense is an AI-powered customer support ticket classification and resolution system. It classifies customer messages into predefined intents and uses an AI agent with tool-based actions to handle order-related requests safely.

## Key Features

- Customer support ticket intent classification.
- Few-shot prompting for improved classification accuracy.
- AI agent for order tracking, cancellations, and refund-related requests.
- Tool-based verification to prevent unsupported customer-facing claims.
- Retry and fallback handling for invalid or unavailable model responses.
- FastAPI endpoint for ticket processing.
- Automated API tests.

## Models Evaluated

- SMALL: `openai/gpt-oss-20b`
- LARGE: `openai/gpt-oss-120b`

## Final Evaluation Results

| Metric | Result |
|---|---:|
| Test intent accuracy | 96.7% |
| Agent action accuracy | 100% |
| Unverified facts sent | 0 |
| Policy violations | 0 |
| API tests passed | 5/5 |
| SMALL cost per 1,000 tickets | $0.124 |
| LARGE cost per 1,000 tickets | $0.245 |

## Tech Stack

- Python
- Jupyter Notebook
- Groq API
- FastAPI
- Pydantic
- pytest

## How to Run

1. Clone the repository.
2. Create and activate a Python virtual environment.
3. Install the required dependencies.
4. Create a `.env` file and add your Groq API key.
5. Open the project notebook in Jupyter or VS Code.
6. Run the notebook cells in order.

**Environment variable:**

`GROQ_API_KEY=your_api_key_here`

Never commit your `.env` file or expose your API key.

## Project Structure

- `TicketSense_Mini_Capstone.ipynb` – Main capstone notebook.
- `README.md` – Project documentation.
- `.gitignore` – Excludes environment files and temporary files.

## Final Note

This project demonstrates AI-based ticket classification, tool-assisted customer support, response verification, safe fallback handling, and API testing.
