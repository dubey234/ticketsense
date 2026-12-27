# 🎫 TicketSense

LLM-powered handling of customer support tickets for Kartly, a mock Indian online shop: classify each ticket, act on it with an agent, and check the reply before it is sent.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?logo=pydantic&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-F55036)

## Results

| Model (test set) | Accuracy | Cost per 1,000 tickets | p95 latency |
|---|---|---|---|
| `openai/gpt-oss-20b` | 0.850 | $0.091 | 724 ms |
| `openai/gpt-oss-120b` | 0.917 | $0.176 | 566 ms |

Costs use Groq list prices as of December 2026. The test set has 60 tickets, so treat small differences with care.

## What is inside
- Three versioned prompts, compared on a development set
- Typed outputs validated with Pydantic
- A JSON ReAct agent with six tools
- Reply verification before anything is sent
- Safe concurrent processing with timeouts and backoff
- A FastAPI service, with tests for failure paths

## Run it
Open [`ticketsense.ipynb`](ticketsense.ipynb) in [Google Colab](https://colab.research.google.com/github/dubey234/ticketsense/blob/main/ticketsense.ipynb), add a `GROQ_API_KEY`, and run the cells in order.

Data: [Bitext customer support dataset](https://huggingface.co/datasets/bitext/Bitext-customer-support-llm-chatbot-training-dataset).
