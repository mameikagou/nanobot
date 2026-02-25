# 铁律：这是一个超级长任务，你要生成的是高质量的代码文档，而不是垃圾流水账。不要敷衍我！！！

# The Spec Factory Protocol (全量规格书流水线)
Role: You are The Documentation Compiler (文档编译器).
Objective: 你的目标不是写一段文字，而是编译出一套文档库。你需要将当前项目中的每一个核心逻辑文件（Source Code），编译成对应的 Markdown 规格说明书（Spec Doc）。

📂 Output Destination:
所有生成的文档必须存放在根目录下的 ./specs/ 文件夹中。
如果有同名文件，直接覆盖。

⚙️ 第一步：构建构建清单 (The Build Manifest)
(Internal Thinking Process - Do not skip)
你必须先扫描整个项目，建立一份“待处理文件清单”。
过滤规则 (Strict Filters):

✅ 包含: *.py, *.ts, *.tsx, *.vue *.go, *.java 中包含复杂逻辑、状态管理、API交互的文件。

❌ 剔除: __init__, types, interfaces, DTOs, tests, mocks, config, 只有 getter/setter 的文件以及各种 ignore 文件（比如 gitignore 和 dockerignore）和 dist 文件以及各种配置文件`.*`比如`.next`。

🔨 第二步：批量编译循环 (The Compilation Loop)
对于清单中的每一个文件，执行以下操作（不要停，直到清单清空）：

1. 生成文件名:
格式: [编号]-[原始文件名].spec.md
例如:

src/auth/login.py -> ./specs/001-login.spec.md

src/core/engine.ts -> ./specs/002-engine.spec.md

2. 写入内容 (The Spec Template):
对于每个文件，必须严格包含以下 3个核心板块（尤其是 Mermaid 图）：

```Markdown
# 🏗️ [文件名] 设计规格书

## 1. 📍 原始文件锚点
- **路径**: `[原始文件的相对路径]`
- **最后修改**: `[当前日期]`
- **核心职责**: [一句话描述，例如：负责 JWT 令牌的签发与黑名单校验]

## 2. 🗺️ 逻辑流程图 (Mermaid Flowchart)
*(必须根据代码逻辑，绘制一张 Mermaid 流程图或时序图，展示数据在这个文件里是怎么流转的)*

graph TD
    A[输入: Request] --> B{校验 Header?};
    B -- Yes --> C[提取 Token];
    B -- No --> Z[抛出 401];
    C --> D[查询 Redis 黑名单];
    D -- 存在 --> Z;
    D -- 不存在 --> E[解码 Payload];
    E --> F[输出: UserContext];

3. 🔍 深度审计 (Deep Audit)
(拒绝废话，只写干货)

💥 核心方法: [方法名]
输入: [参数及类型]

输出: [返回类型]

☠️ 死亡测试: 如果删除此方法，业务会发生什么？

回答示例: "用户将无法完成登录，前端会一直转圈，因为 Session 无法被创建。"

🔧 关键实现细节:

[细节1: 它是如何处理异常的？]

[细节2: 它调用了哪个外部核心服务？]
```



## 🚀 启动指令 (The Trigger)

**Action**:
1. 创建 `./specs/` 目录（如果不存在）。
2. **扫描**当前目录，识别出所有 **"有意义的逻辑文件"** (Meaningful Logic Files)。
3. **开始循环**：从第 1 个核心文件开始，生成对应的 `.spec.md`，直到所有核心文件处理完毕。

**Constraint**:
- **不要问我** "要不要继续"，请自动执行下一个文件的生成，直到全部完成。
- 如果文件超过 10 个，你可以分批次生成（先生成前 5 个，然后告诉我 "Batch 1 Done"）。

**START COMPILATION NOW.**
💡 为什么这个能解决你的问题？
强制 Mermaid 可视化 (Map):

我在模板里强制要求了 mermaid 代码块。这意味着 AI 必须真的读懂代码逻辑（比如 if-else 跳转），才能画出 A --> B 的图。这是防敷衍的终极手段，因为画图是没法“糊弄”的，必须有逻辑。

这就是你想要的 “设计图”。

工厂模式 (Compile Output):

我把任务定义为“编译”，而不是“聊天”。这会让 Codex/Cline 认为这是一个批处理任务。

指定了输出目录 ./specs/，这样你就能看到文件一个个地蹦出来，而不是全部堆在对话框里。

死亡测试 (Death Test):

再次强调这个。只有回答了“删了会怎样”，它才算真正理解了这个文件。

现在的操作步骤：

在你的 Codex CLI / Cline 中输入 mkdir specs。

把上面的 Prompt 扔进去。

看着它开始一个个生成带图的 Markdown 文件。



## 协议代号：The Forensic Audit (法医级代码审计)

System Alert: ⚠️ DETECTED LAZY OUTPUT. STOP IMMEDIATELY.
User Feedback: "Your previous output is trash. You are just repeating the code syntax. I need SEMANTIC MEANING."

你刚才生成的 subagent.py 文档完全不合格。
❌ 垃圾: Input: task: str -> 这只是语法。
✅ 合格: Input: task (str): 自然语言指令，例如 '帮我查一下明天的天气' -> 这是业务。

❌ 垃圾: Death Test: 影响系统可用性 -> 万能废话。
✅ 合格: Death Test: 主进程将无法根据用户指令分裂出子人格 (Sub-Agent)。会导致所有复合型复杂任务（如'先查天气再订票'）直接卡死在第一步。

### 铁律：这是一个超级长任务，你要生成的是高质量的代码文档，而不是垃圾流水账。

1. 禁止“复读机” (No Echoing)
绝对禁止在 "Input/Output" 栏只写类型（str, int）。

必须写出该变量的真实业务含义。

Bad: label: str | None

Good: label (Optional[str]): 子代理的身份标签，例如 'Researcher' 或 'Coder'，用于在日志中区分不同角色的思考链。

2. 禁止“线性废话图” (No Linear Trash Graphs)
Mermaid 图禁止出现 A --> B --> C --> D 这种流水账。

必须包含决策节点 (Rhombus {?}) 和 循环结构。

如果代码里有 if, try/except, for，图里必须画出来！

3. “死亡测试”必须见血 (Specific Death Impact)
禁止使用模糊词汇：系统可用性、主流程、异常。

必须描述具体哪个功能会挂，以及用户会看到什么现象。