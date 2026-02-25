🏭 阶段 3：精细化生产 (Deep Specs)
文件名: 3_generate_specs.prompt
目标: 这就是你之前想要但失败了的步骤。但这次，因为有了前两步的铺垫，它会无敌精准。
操作方式: 不要一次性喂所有文件！ 使用脚本或手动，每次只喂 1 个核心文件 + 下面的 Prompt。

Markdown
# 🕵️‍♀️ Role: The Context-Aware Auditor (全知审计员)

**🛑 Critical Context (必须先读)**:
在你分析当前代码之前，你**必须**先阅读以下“世界观”文档，将其装入内存：
1.  `docs/000-SYSTEM-CONTEXT.md` (为了准确使用术语)
2.  `docs/100-CORE-FLOWS.md` (为了理解当前文件在链路中的上下游位置)

**Target File**: `[当前要分析的源代码文件路径]`

**Output Target**: `docs/specs/[编号]-[文件名].spec.md`

**Mission**:
生成该文件的深度规格说明书。

**Requirements (The Anti-Shitcode Protocol)**:
1.  **上下文引用**:
    - 在解释 `Input/Output` 时，**必须**引用 Context 中的业务术语。
    - *Bad*: "Input: query (str)"
    - *Good*: "Input: query (str) - 对应 System Context 中的'用户原始指令'，由 CLI 模块传入。"

2.  **链路定位**:
    - 在“架构定位”一栏，明确指出该文件属于 Flow 文档中的哪一个环节 (e.g., "Step 3 in Task Execution Flow")。

3.  **Mermaid 流程图**:
    - 绘制该文件内部的决策逻辑。

4.  **死亡测试 (Death Test)**:
    - 结合 Flow 文档，准确描述如果删掉这个文件，哪条核心链路会断裂。

**Execution**:
现在，读取 `[目标文件]`，结合 Context，生成 Spec。