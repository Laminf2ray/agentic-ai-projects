# Agentic AI Projects

Projects built while working through Ed Donner's *Master AI Agents in 30 Days* course: from LLM workflow patterns to deployed agents.

| # | Project | What it does | Stack | Demo |
|---|---------|--------------|-------|------|
| 01 | [Foundations Labs](01-foundations-labs) | Business-idea generation and an evaluator–optimizer loop comparing multiple LLMs | OpenAI, Anthropic, Gemini, DeepSeek, Groq | – |
| 02 | [Digital Twin](02-digital-twin) | A chatbot that answers as me, with tool calls and a Gemini evaluator that checks and reruns weak replies | OpenAI, Gemini, Gradio, HF Spaces | [Live](https://huggingface.co/spaces/Lamin2ray/twin) |

## Open-source contributions
Merged into the course repo's `community_contributions`:
- [PR #1746](https://github.com/ed-donner/agents/pull/1746)
- [PR #1770](https://github.com/ed-donner/agents/pull/1770)

## Run locally
cp .env.example .env   # add your keys
cd 02-digital-twin
uv pip install -r requirements.txt
python app.py
