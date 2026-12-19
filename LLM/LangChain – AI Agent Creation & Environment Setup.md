# LangChain Agent – Environment Setup

### 1. Import libraries

```
import os
from dotenv import load_dotenv
from langchain.agents import create_agent
```

- `os`: Access environment variables.
    
- `load_dotenv`: Loads variables from the `.env` file.
    
- `create_agent`: Creates an AI agent using LangChain.
    

### 2. Load API Key

```
load_dotenv()
os.environ["OPENAI_API_KEY"] = os.getenv("OPENAI_API_KEY")
```

- `load_dotenv()` – Loads the API key from the `.env` file.
    
- `os.getenv()` – Retrieves the API key.
    
- `os.environ` – Sets an environment variable.
    

**Note:** The second line is redundant after `load_dotenv()`.

### 3. Create an AI Agent

```
agent = create_agent(
    model="gpt-3.5-turbo",
    tools=[],
    system_prompt="You are a beautiful assistant"
)
```

- `model` – Specifies the LLM used by the agent.
    
- `tools=[]` – No additional tools are provided.
    
- `system_prompt` – Defines the agent's role and behaviour.
    
- `agent` – Stores the created AI agent.
    

### 4. Invoke the Agent

```
response = agent.invoke({
    "messages": [
        {"role": "user", "content": "What is Python?"}
    ]
})
print(response["messages"][-1].content)
```

- `invoke()` – Sends user input to the agent and executes it.
    
- `response` – Stores the agent's output.
    

### Key Concepts

- **LLM:** Language model that generates responses.
    
- **AI Agent:** Uses an LLM to process requests and can execute tasks using tools.
    
- **System Prompt:** Instructions that define agent behaviour.
    
- **Tools:** Functions that give an agent additional capabilities.
    
- **API Key:** Credential used to authenticate API requests.