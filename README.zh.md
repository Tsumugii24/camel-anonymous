# CAMEL: 用于AI社会研究的通信代理

CAMEL 是一个开源框架，致力于探索智能体的扩展规律。我们相信，大规模研究这些智能体可以为理解其行为、能力和潜在风险提供宝贵见解。为促进该领域的研究，我们实现并支持各种类型的智能体、任务、提示、模型和模拟环境。

## 框架设计原则

### 可演化性
该框架使多智能体系统能够通过生成数据和与环境交互来持续演化。这种演化可以通过具有可验证奖励的强化学习或监督学习来驱动。

### 可扩展性
该框架旨在支持数百万个智能体的系统，确保大规模的高效协调、通信和资源管理。

### 状态性
智能体保持有状态的记忆，使其能够与环境进行多步交互并高效处理复杂任务。

### 代码即提示
每一行代码和注释都作为智能体的提示。代码应该清晰易读，确保人类和智能体都能有效理解。

## 为什么选择此框架进行研究？

| 特性 | 描述 |
|:---|:---|
| 大规模智能体系统 | 模拟多达100万个智能体，研究复杂多智能体环境中的涌现行为和扩展规律。 |
| 动态通信 | 实现智能体之间的实时交互，促进无缝协作以处理复杂任务。 |
| 状态记忆 | 使智能体能够保留和利用历史上下文，改善长期交互中的决策。 |
| 支持多种基准测试 | 利用标准化基准严格评估智能体性能，确保可重复性和可靠比较。 |
| 支持不同智能体类型 | 使用各种智能体角色、任务、模型和环境，支持跨学科实验和多样化研究应用。 |
| 数据生成和工具集成 | 自动创建大规模结构化数据集，同时与多种工具无缝集成，简化合成数据生成和研究工作流程。 |

## 快速开始

安装包：

```bash
pip install camel-ai
```

### 从 ChatAgent 开始

此示例演示如何创建 `ChatAgent` 并使用 DuckDuckGo 执行搜索查询。

1. **安装工具包：**

```bash
pip install 'camel-ai[web_tools]'
```

2. **设置 OpenAI API 密钥：**

```bash
export OPENAI_API_KEY='your_openai_api_key'
```

3. **运行以下 Python 代码：**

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

response = agent.step("什么是多智能体系统？")
print(response.msgs[0].content)
```

## 核心模块

| 模块 | 描述 |
|:---|:---|
| **智能体** | 用于自主操作的核心智能体架构和行为。 |
| **智能体社会** | 用于构建和管理多智能体系统和协作的组件。 |
| **数据生成** | 合成数据创建和增强的工具和方法。 |
| **模型** | 用于智能体智能的模型架构和定制选项。 |
| **工具** | 用于专门智能体任务的工具集成。 |
| **记忆** | 用于智能体状态管理的记忆存储和检索机制。 |
| **存储** | 用于智能体数据和状态的持久存储解决方案。 |
| **基准测试** | 性能评估和测试框架。 |
| **解释器** | 代码和命令解释能力。 |
| **数据加载器** | 数据摄取和预处理工具。 |
| **检索器** | 知识检索和RAG组件。 |
| **运行时** | 执行环境和进程管理。 |

## 许可证

源代码采用 Apache 2.0 许可证。

## 引用

[引用信息已移除以进行匿名审稿]
