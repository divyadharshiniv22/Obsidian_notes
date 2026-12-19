# LangChain: A Short Introduction

LangChain is an open-source framework for building applications and agents powered by large language models (LLMs). It provides standard building blocks so you can swap models, connect data sources, and chain steps together without rewriting glue code each time.

## Core ideas

- **Models:** a common interface over chat models and embedding models from many providers, so switching providers is usually a one-line change.
- **Prompts:** templates that fill in variables and build the messages sent to a model.
- **Chains and runnables:** small steps composed with the `|` operator, e.g. `prompt | model | parser`. Every component shares the same `invoke`, `stream`, and `batch` methods.
- **Output parsers:** turn raw model text into structured data such as strings, JSON, or Pydantic objects.
- **Tools:** Python functions the model can call, such as search, a calculator, or an API.
- **Retrieval (RAG):** load documents, split them, embed them, store them in a vector store, and fetch relevant chunks to ground the model's answers.
- **Memory and state:** keep conversation history or other state across turns.

## 

| Package                | Purpose                                                            |
| ---------------------- | ------------------------------------------------------------------ |
| `langchain-core`       | Base interfaces and the runnable/chain abstractions                |
| `langchain`            | Higher-level components and the `create_agent` entry point         |
| `langgraph`            | Low-level orchestration for stateful, controllable agent workflows |
| `langchain-<provider>` | Provider integrations, e.g. `langchain-openai`                     |

## Minimal example

```python
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser

prompt = ChatPromptTemplate.from_messages([
    ("system", "You are a concise assistant."),
    ("human", "Explain {topic} in one sentence."),
])

# Any chat model integration can go here, e.g. from langchain_openai import ChatOpenAI
model = ...  # replace with a configured chat model

chain = prompt | model | StrOutputParser()
print(chain.invoke({"topic": "vector databases"}))
```

## When to use it

- You want to build LLM apps quickly and keep the option to change providers.
- You need retrieval over your own documents (RAG).
- You are building agents that call tools and need reliable, inspectable control flow (via LangGraph).

LangChain adds abstraction, so for very simple one-off API calls a provider's SDK directly may be enough.

## Related

- [[INTRO]]
