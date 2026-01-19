# CAMEL: Communicative Agents for AI Society Study

CAMEL is an open-source framework dedicated to finding the scaling laws of agents. We believe that studying these agents on a large scale offers valuable insights into their behaviors, capabilities, and potential risks. To facilitate research in this field, we implement and support various types of agents, tasks, prompts, models, and simulated environments.

## Framework Design Principles

### Evolvability
The framework enables multi-agent systems to continuously evolve by generating data and interacting with environments. This evolution can be driven by reinforcement learning with verifiable rewards or supervised learning.

### Scalability
The framework is designed to support systems with millions of agents, ensuring efficient coordination, communication, and resource management at scale.

### Statefulness
Agents maintain stateful memory, enabling them to perform multi-step interactions with environments and efficiently tackle sophisticated tasks.

### Code-as-Prompt
Every line of code and comment serves as a prompt for agents. Code should be written clearly and readably, ensuring both humans and agents can interpret it effectively.

## Why Use This Framework for Your Research?

| Feature | Description |
|:---|:---|
| Large-Scale Agent System | Simulate up to 1M agents to study emergent behaviors and scaling laws in complex, multi-agent environments. |
| Dynamic Communication | Enable real-time interactions among agents, fostering seamless collaboration for tackling intricate tasks. |
| Stateful Memory | Equip agents with the ability to retain and leverage historical context, improving decision-making over extended interactions. |
| Support for Multiple Benchmarks | Utilize standardized benchmarks to rigorously evaluate agent performance, ensuring reproducibility and reliable comparisons. |
| Support for Different Agent Types | Work with a variety of agent roles, tasks, models, and environments, supporting interdisciplinary experiments and diverse research applications. |
| Data Generation and Tool Integration | Automate the creation of large-scale, structured datasets while seamlessly integrating with multiple tools, streamlining synthetic data generation and research workflows. |

## Quick Start

Install the package:

```bash
pip install camel-ai
```

### Starting with ChatAgent

This example demonstrates how to create a `ChatAgent` and perform a search query using DuckDuckGo.

1. **Install the tools package:**

```bash
pip install 'camel-ai[web_tools]'
```

2. **Set up your OpenAI API key:**

```bash
export OPENAI_API_KEY='your_openai_api_key'
```

3. **Run the following Python code:**

```python
from camel.models import ModelFactory
from camel.types import ModelPlatformType, ModelType
from camel.agents import ChatAgent
from camel.toolkits import SearchToolkit

model = ModelFactory.create(
  model_platform=ModelPlatformType.OPENAI,
  model_type=ModelType.GPT_4O,
  model_config_dict={"temperature": 0.0},
)

search_tool = SearchToolkit().search_duckduckgo

agent = ChatAgent(model=model, tools=[search_tool])

response = agent.step("What is multi-agent systems?")
print(response.msgs[0].content)
```

## Key Modules

| Module | Description |
|:---|:---|
| **Agents** | Core agent architectures and behaviors for autonomous operation. |
| **Agent Societies** | Components for building and managing multi-agent systems and collaboration. |
| **Data Generation** | Tools and methods for synthetic data creation and augmentation. |
| **Models** | Model architectures and customization options for agent intelligence. |
| **Tools** | Tools integration for specialized agent tasks. |
| **Memory** | Memory storage and retrieval mechanisms for agent state management. |
| **Storage** | Persistent storage solutions for agent data and states. |
| **Benchmarks** | Performance evaluation and testing frameworks. |
| **Interpreters** | Code and command interpretation capabilities. |
| **Data Loaders** | Data ingestion and preprocessing tools. |
| **Retrievers** | Knowledge retrieval and RAG components. |
| **Runtime** | Execution environment and process management. |

## What Can You Build?

### 1. Data Generation
- Chain-of-Thought (CoT) data generation
- Self-instruct data generation
- Source-to-synthetic data pipelines
- Self-improving data generation

### 2. Task Automation
- Role-playing multi-agent systems
- Workforce coordination
- RAG pipelines

### 3. World Simulation
- Large-scale agent simulations
- Social behavior modeling

## Cookbooks

### Basic Concepts
- Creating Your First Agent
- Creating Your First Agent Society
- Message Handling Best Practices

### Advanced Features
- Tool Integration
- Memory Systems
- Retrieval-Augmented Generation (RAG)
- Graph RAG
- Agent Tracking

### Model Training & Data Generation
- Data Generation and Fine-tuning
- CoT Data Generation
- Function Call Data Generation

### Multi-Agent Systems & Applications
- Role-Playing Data Scraping
- Hackathon Judge Committees
- Customer Service Bots

### Data Processing
- Video Analysis
- Web Data Ingestion
- PDF Processing

## License

The source code is licensed under Apache 2.0.

## Citation

[Citation information removed for anonymous review]
