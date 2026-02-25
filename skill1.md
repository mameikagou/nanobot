# 步骤一

文件名: 1_generate_context.prompt
目标: 忽略所有细节，只看骨架，生成项目的“宪法”。
输入给 AI: 根目录下的 README.md, package.json (或 pyproject.toml), 以及入口文件 (main.py / index.ts)。

Markdown
# 🗺️ Role: The Chief Architect (首席架构师)

**Mission**:
你现在的任务不是写代码，而是进行**顶层架构测绘**。
请扫描当前项目的**根目录配置**和**入口文件**，忽略具体业务逻辑，生成一份全局指导文档。

**Output Target**: `docs/000-SYSTEM-CONTEXT.md`

**Content Requirements**:
1.  **产品定义 (Product Definition)**:
    - 用**一句话**定义这个项目是做什么的？(例如: "一个基于 MCP 协议的轻量级 CLI 智能体框架")
    - **核心名词表 (Glossary)**: 提取项目中出现的 3-5 个核心概念（如 `Task`, `Skill`, `Memory`），并给出**业务定义**（不是代码定义）。

2.  **技术栈全景 (Tech Stack Radar)**:
    - 语言/框架: (e.g., Python 3.10, FastAPI)
    - 关键库: (e.g., LangChain, Pydantic, ChromaDB)
    - 协议: (e.g., Model Context Protocol)

3.  **高层架构图 (C4 Level 1 - System Context)**:
    - 使用 `mermaid` 绘制。
    - 展示 User, CLI, Core Agent, External Tools, DB 之间的宏观关系。

**Execution**:
只读取根目录配置文件和入口文件。**不要**去扫描 `src/utils` 或深层目录。
现在，生成 `docs/000-SYSTEM-CONTEXT.md`。

# 步骤二
文件名: 2_trace_flows.prompt
目标: 找出数据是怎么流动的。这是为了防止后面写 Spec 时出现“孤岛效应”。
输入给 AI: docs/000-SYSTEM-CONTEXT.md (刚生成的) + 核心逻辑目录 (如 src/agent/, src/core/)。

Markdown
# 🔗 Role: The System Analyst (系统分析师)

**Context Injection**:
请先阅读 `docs/000-SYSTEM-CONTEXT.md`，理解核心名词和架构。

**Mission**:
你的任务是追踪项目中最核心的 **2-3 条业务链路**，并生成链路图。
**不要覆盖所有文件**，只关注核心路径！

**Output Target**: `docs/100-CORE-FLOWS.md`

**Scenarios (请自动识别并补充):**
1.  **启动链路**: 系统是如何初始化的？(Config -> IoC Container -> Main Loop)
2.  **核心业务链路**: (例如: 用户输入指令 -> 意图识别 -> 工具调用 -> 结果返回)

**Content Requirements**:
对于每一条链路：
1.  **参与者**: 列出涉及的关键文件 (e.g., `cli.py`, `orchestrator.py`, `tool_registry.py`)。
2.  **时序图 (Mermaid Sequence Diagram)**:
    - 必须展示**函数级**的调用顺序。
    - 必须展示**数据结构**的变化 (e.g., `str` -> `AgentMessage` -> `ToolOutput`)。

**Execution**:
扫描核心逻辑层。生成 `docs/100-CORE-FLOWS.md`。