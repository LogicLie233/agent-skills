# agent-skills

> High-quality reusable cognitive Skills for Claude, Codex, Gemini CLI,
> OpenAI Agents, and other LLM Agents.
>
> Persona is data, not a prompt. This repo defines how AI agents describe,
> distill, and reuse a persona in a structured, machine-readable way.

---

## Chinese / 中文

### 这是什么

gent-skills 是**一套标准 + 两份说明书**，不是可执行文件。

- **Persona Schema v1.0**：定义了 AI Agent 描述人格的标准格式（11 个维度，每项带置信度和证据引用）
- **Persona Distiller**：说明书一。告诉 AI 如何从原始素材蒸馏出结构化人格数据
- **Role-Play**：说明书二。告诉 AI 有了人格数据之后如何以这个人的身份对话

### 用户使用流程

`
1. 你下载这个仓库
       |
2. 你收集目标人物的素材（访谈/文章/聊天记录等）
       |
3. 你在 AI 工具中激活 Distiller，投喂素材
       |  AI 读取说明书，按 15 步工作流处理
       |  输出: persona.md（结构化人格数据）
       v
4. 你激活 Role-Play，加载 persona.md
       |  AI 读取说明书，按 9 步 Runtime 逻辑运行
       |  以目标人物的身份和你对话
       v
5. 聊完。persona.md 可以保存、分享、复用
`

### 需要多少素材？

素材量决定输出质量，但零门槛可用。

| 素材量 | 能做什么 | 置信度 |
|:--|:--|:--|
| 几条微博/朋友圈 | 语气、常用词、几个表面观点 | 低 (0.3-0.5) |
| 几篇访谈 + 聊天记录 | 思维模型、价值观排序、知识边界 | 中 (0.5-0.75) |
| 50+ 来源，跨越数年 | 几乎能预测新情境下的反应 | 高 (0.75-0.95) |

素材不够的时候，Runtime 会自动进入简化模式：

- 置信度高的维度（语言风格）正常激活
- 置信度中的维度（思维模型）软着演，留有余地
- 置信度极低的维度（深层价值观）不演，用 Unknown Handler 处理

**这不是那个人的数字克隆**。它是在那个人的数据上运行的一致性模拟。
最有价值的地方在于：你问一个他没说过的问题，他能用一个合理的方式回答——
那个方式跟他的思维模式、价值观、语言习惯一致。

### 目录结构

`	ext
agent-skills/
|-- README.md                  # 本文件
|-- LICENSE                    # 使用条款
|-- docs/
|   +-- Persona-Schema.md      # 核心标准：Persona 数据格式 v1.0
|-- skills/
|   +-- persona/
|       +-- persona-distiller/ # 说明书一：从素材蒸馏出结构化人格
|       +-- role-play/         # 说明书二：加载人格后对话
`

### 开发路线

| 阶段 | 组件 | 状态 |
|:--|:--|:--|
| 1 | Persona Schema v1.0 | 已完成 |
| 2 | Persona Distiller | 已完成 |
| 3 | Role-Play | 已完成 |
| 4-6 | Writing-Style / Dialogue / Memory | 待开发 |

### 许可证

agent-skills License — 非商业用途、合法合规、尊重他人、保留署名。
详见 LICENSE 文件。

---

## English

### What This Is

gent-skills is **one standard + two instruction sets**, not executable code.

- **Persona Schema v1.0**: a standard format describing a persona in 11 structured dimensions, each with confidence scores and evidence references
- **Persona Distiller**: instruction set telling AI how to distill raw materials into structured persona data
- **Role-Play**: instruction set telling AI how to converse as the persona once the data is ready

### User Flow

`
1. Clone this repo
       |
2. Gather material (interviews, articles, chat logs, etc.)
       |
3. Activate Distiller in your AI tool, feed the material
       |  AI reads the spec, runs 15-step workflow
       |  Output: persona.md
       v
4. Activate Role-Play with the persona.md
       |  AI reads the spec, runs 9-step Runtime logic
       |  Converse as the target persona
       v
5. Done. persona.md can be saved, shared, and reused.
`

### How Much Material Do You Need?

| Volume | What you get | Confidence |
|:--|:--|:--|
| A few posts | Tone, common words, surface opinions | Low (0.3-0.5) |
| Interviews + chat logs | Thinking model, values, knowledge boundary | Medium (0.5-0.75) |
| 50+ sources across years | Near-predictable responses in new situations | High (0.75-0.95) |

With limited material, the Runtime simplifies automatically:
high-confidence dimensions play fully, medium ones play softly,
very low ones use the Unknown Handler instead of fabricating.

**This is not a digital clone.** It is a consistency simulation running on the persona's data. Its real value: when you ask something the persona has never said, it can infer a plausible answer -- one consistent with their thinking model, values, and language patterns.

### Directory Structure

`	ext
agent-skills/
|-- README.md
|-- LICENSE
|-- docs/
|   +-- Persona-Schema.md      # Core standard
|-- skills/
|   +-- persona/
|       +-- persona-distiller/ # Instruction set: distill persona from material
|       +-- role-play/         # Instruction set: converse as the persona
`

### Roadmap

| Phase | Component | Status |
|:--|:--|:--|
| 1 | Persona Schema v1.0 | Complete |
| 2 | Persona Distiller | Complete |
| 3 | Role-Play | Complete |
| 4-6 | Writing-Style / Dialogue / Memory | Pending |

### License

agent-skills License -- non-commercial, legal compliance, respect others, attribution required. See LICENSE file for details.
