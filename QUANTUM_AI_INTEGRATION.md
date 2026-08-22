# CRMS × QuantumChatBot Integration

## What was integrated

The original `quantum_LLM.zip` contains:
- `quantum_model.py`
- `app.py` (Gradio UI)

CRMS now uses the original Quantum-Qwen engine as a Flask service instead of starting a second Gradio application.

### New structure

```text
quantum_ai/
├── __init__.py
├── quantum_model.py
└── chat_service.py

services/
└── ai_context_service.py

routes/
└── ai_routes.py

services/
└── ai_service.py

templates/ai/
└── assistant.html
```

## Architecture

```text
CRMS Dashboard
    |
    +--> /ai/assistant
    |
    +--> /ai/ask
            |
            v
       AIService
            |
            +--> AIContextService
            |      |
            |      +--> RepairTicket
            |      +--> RepairHistory
            |      +--> Customer
            |      +--> Device
            |      +--> Vendor
            |
            v
       QuantumChatService
            |
            v
       QuantumChatEngine
            |
            +--> Quantum Layer
            |
            +--> Qwen2.5-1.5B-Instruct
```

## Important design choice

The Quantum-Qwen model is **lazy-loaded**. Starting Flask does not immediately load the 1.5B model.

The first request that actually requires natural-language Quantum-Qwen generation loads the model.

Operational count questions such as:

- `目前有幾筆維修案件？`
- `目前有幾筆案件正在維修？`
- `目前有哪些案件等待零件？`

are answered directly from SQLite/SQLAlchemy so the AI cannot hallucinate those numbers.

## Installation

Install the existing CRMS requirements and the Quantum-Qwen dependencies:

```bash
pip install -r requirements.txt
```

If you use a specific PyTorch CUDA build, install the appropriate PyTorch build for your NVIDIA driver first.

The default model is:

```text
Qwen/Qwen2.5-1.5B-Instruct
```

You can change it with:

```text
QUANTUM_QWEN_MODEL=your/model/name
```

## Run

From the CRMS project root:

```bash
python app.py
```

Then login to CRMS and open:

```text
AI 助手
```

The page is:

```text
/ai/assistant
```

The API is:

```text
POST /ai/ask
```

## Ticket-aware AI

You can enter either:

```text
CRMS-20260822153000
```

or:

```text
25
```

in the Ticket Context box.

The AI context then includes:
- ticket number
- title
- problem
- status
- priority
- assigned engineer
- assigned vendor
- solution
- latest repair history

## Security

The AI route requires the existing CRMS JWT:

```python
@jwt_required()
```

The AI context deliberately excludes:
- passwords
- password hashes
- JWT tokens
- account secrets

The current AI implementation is read/analyze only. It does not automatically update tickets.

## Next integration stage

Recommended next steps:

1. AI-02: Ticket detail page -> "Ask Quantum AI about this ticket"
2. AI-03: RepairHistory-aware diagnosis
3. AI-04: CRMS repair knowledge RAG
4. AI-05: AI Tool Calling
5. AI-06: Engineer repair-note assistant
6. AI-07: Quotation suggestion
7. AI-08: Human-confirmed ticket updates

Do not allow automatic database mutation by the model until an explicit confirmation workflow is implemented.
