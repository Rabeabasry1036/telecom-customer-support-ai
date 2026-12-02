# TeleSupport AI — Telecom Customer Support Assistant

An AI-powered telecom customer support project that combines structured customer information extraction with an LLM-powered tool-calling assistant.

## Project Overview

This project demonstrates two core capabilities:

1. **Structured Customer Information Extraction**  
   Extracts customer details from natural-language messages and validates the output against a Pydantic schema.

2. **Tool-Calling Telecom Support Assistant**  
   Uses a LangChain agent to respond to telecom-related requests by invoking Python tools when needed.

## Features

- Extracts customer name, phone number, location, issue category, sentiment, urgency, and a short summary.
- Validates generated structured data with Pydantic.
- Integrates with Google's Gemini API through the OpenAI-compatible SDK interface.
- Runs a local Gemma model through Ollama.
- Compares cloud and local model latency and extraction consistency.
- Implements four telecom support tools:
  - `get_balance`
  - `get_data_packages`
  - `create_support_ticket`
  - `check_network_status`
- Supports multiple tool calls for a single customer request.
- Includes an interactive command-line conversation loop.

## Tech Stack

- Python
- Pydantic
- LangChain
- Google Gemini API
- Ollama
- Gemma
- OpenAI Python SDK
- Google Colab

## Project Workflow

```text
Customer Message
      |
      v
LLM-based Information Extraction
      |
      v
Structured JSON Output
      |
      v
Pydantic Validation
      |
      +------------------------------+
      |                              |
      v                              v
Cloud Gemini                    Local Gemma
      |                              |
      +---------------+--------------+
                      |
                      v
             Result / Latency Comparison


Customer Query
      |
      v
LangChain AI Agent
      |
      v
Intent and Tool Selection
      |
      +----------+-----------+-------------+----------------+
      |          |           |             |
      v          v           v             v
   Balance    Packages    Support       Network
    Tool        Tool      Ticket Tool   Status Tool
      |          |           |             |
      +----------+-----------+-------------+
                      |
                      v
              Assistant Response
```

## Repository Contents

```text
telecom-customer-support-ai/
├── TeleSupport_AI_Assignment.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Setup and Usage

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/telecom-customer-support-ai.git
cd telecom-customer-support-ai
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the notebook

The notebook was developed for Google Colab. Upload `TeleSupport_AI_Assignment.ipynb` to Google Colab and execute the cells in order.

### 4. Configure the Gemini API key

In Google Colab, open **Secrets** (the key icon in the sidebar), add a secret named:

```text
GEMINI_API_KEY
```

Enable notebook access to this secret. The notebook retrieves the key through `google.colab.userdata`; do not paste API keys directly into the notebook or commit them to GitHub.

### 5. Local model (Ollama)

The notebook also installs and starts Ollama in its runtime and pulls the Gemma model used in the experiment. This step requires sufficient compute resources, memory, and model storage. The local-model section is designed for a compatible runtime; it may not run in every environment.

## Evaluation Notes

The notebook reports a comparison between Gemini and local Gemma using five sample customer messages. In the recorded experiment:

- Both models processed all five messages and passed Pydantic schema validation.
- The recorded average latency was 1.19 seconds for Gemini and 200.81 seconds for local Gemma.
- Category and sentiment outputs matched across the five examples.
- Some urgency and summary outputs differed.

These are results from a small demonstration, not a general benchmark. No manually labelled ground-truth dataset was used, so the comparison does not establish model accuracy.

## Important Limitations

- Telecom account, package, and network information is represented by mock in-memory data.
- The support-ticket tool generates a demonstration ticket ID; it does not connect to a real telecom ticketing system.
- The project is a prototype/assignment implementation, not a production customer-support service.
- Do not use real customer personal information in public examples.

## Future Improvements

- Build a REST API using FastAPI or Flask.
- Connect tools to a database and a real backend service.
- Add persistent conversation memory and session management.
- Add automated tests for extraction, validation, and tool execution.
- Evaluate extraction quality against a larger, manually labelled dataset.
- Add a web-based chat interface.

## Author

**Rabea Basry**

- GitHub: https://github.com/Rabeabasry1036

---

If you find this project useful, feel free to explore the notebook and its implementation.
