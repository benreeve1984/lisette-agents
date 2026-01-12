# Lisette Agents

A collection of Jupyter notebooks demonstrating agentic AI patterns using [Lisette](https://github.com/AnswerDotAI/lisette) - a minimal Python library for building LLM agents.

## What is Lisette?

Lisette makes it trivially easy to give LLMs tools. Define a Python function with type hints and a docstring, pass it to `Chat()`, and the LLM can call it. That's it.

```python
from lisette import Chat

def get_weather(city: str) -> str:
    """Get current weather for a city."""
    # Your implementation here
    return f"Weather in {city}: 22C, Sunny"

agent = Chat("gpt-5-mini", tools=[get_weather], temp=1)
agent("What's the weather in Tokyo?")
```

While these examples use OpenAI models, Lisette works with many providers including Anthropic, Google, Groq, OpenRouter, and local models.

## Notebooks

| # | Notebook | What You'll Learn |
|---|----------|-------------------|
| 1 | **Foundations** | Basic chat, system prompts, multi-turn conversations, tool definition |
| 2 | **PDF Reading** | Extract text and render pages as images for multimodal analysis |
| 3 | **Word Documents** | Read and write .docx files programmatically |
| 4 | **Web Tools** | Search the web and fetch page content |
| 5 | **Weather** | Call external APIs (Open-Meteo) |
| 6 | **PDF Forms** | Fill PDF forms by analyzing their structure |
| 7 | **Browser** | Automate web browsers with Selenium |
| 8 | **Deep Research** | Multi-step research with scratchpad memory and markdown reports |
| 9 | **Streaming** | Stream responses token-by-token |

## Setup

```bash
# Clone and install dependencies
git clone https://github.com/yourusername/lisette-agents.git
cd lisette-agents
pip install -r requirements.txt

# Set up API keys
cp .env.example .env
# Edit .env with your keys:
# - OPENAI_API_KEY (required)
# - EXA_API_KEY (for web search notebooks)
```

## Requirements

- Python 3.10+
- API keys for OpenAI and Exa for web search (but Lisette supports a wide range of LLM inference providers)
- Chrome browser (for notebook 7)

## Key Concepts

**Tools are just functions.** Type hints tell the LLM what arguments to pass. Docstrings tell it when to use the tool.

**`max_steps` controls agentic loops.** Set it higher for multi-step tasks like research.

**`return_all=True` shows the trace.** See every tool call and response for debugging.

**External memory extends context.** The deep research notebook demonstrates using files as a scratchpad for long-running tasks.

