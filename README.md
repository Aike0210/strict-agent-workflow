# 🛡️ Strict Agent Workflow

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![AI-Driven](https://img.shields.io/badge/AI-Driven-success)
![Workflow](https://img.shields.io/badge/Workflow-Strict-red)

> A strict, documentation-first, state-synced workflow for AI Agents.  
> **把你的 AI 助手从“听凭想象的打字机”驯化成“严控进度的技术经理”。**

## 🤔 痛点：为什么要用这个工作流？

我们在使用各大 AI 编程代理（如 Cursor, Windsurf, Cline 等）进行中大型项目开发时，经常遇到以下头疼的问题：
1. **盲目发散 (Hallucination)**：一次性给出一个大需求，AI 立刻开始凭空想象长篇大论地写代码，最后根本跑不通，排错成本极高。
2. **状态丢失 (Context Loss)**：随着对话加深，AI 忘记了最初的架构设计，也不清楚当前还剩什么没做，代码越改越乱。
3. **拒绝最小验证 (Ignore MVP)**：不跑通当前子功能的核心闭环就进入下一步，导致错误不断在深层累加。

**Strict Agent Workflow** 就是为了解决上述问题而生的。通过极强的“角色设定”与“约束条件”，强制 AI 在每一次对话、每一次修改前，都必须参考并更新进度文件，实现 **“文档驱动 → 最小验证（MVP） → 状态同步检查”** 的核心闭环。

---

## 💡 核心杀手锏：完美解决“AI 遗忘”与“长对话崩溃”

随着项目不断推进，单次对话的长度往往会轻易突破 AI 的上下文窗口（Context Window）极限，导致 AI 变笨、遗忘或者胡言乱语。

通过 **Strict Agent Workflow**，**你的项目不再依赖脆弱的聊天记录。所有的“工作记忆”都被物理持久化到了硬盘（`.docs/开发计划.md`）中**。这意味着：

🔥 **你可以随时随地开启一个“首屏清空的新对话 (New Chat)”！**
全新的 AI 助理接入后，会第一时间去读取这个带有勾选状态 `[x]` 和补充 `备注` 的计划表。它能瞬间恢复记忆，准确知道：
- 昨天你做到了哪一步？
- 已经完成了什么功能？
- 当前处于哪个里程碑阶段？
- 接下来应该立刻着手解决什么任务？

**利用文件状态取代聊天记录，这彻底打破了 AI 单次对话长度的隐形天花板。**

---

## 🚀 如何接入到你的项目中 (Installation)

本工作流支持所有主流的 AI 编程工具。你只需要完成两步，即可让严谨的 AI 流程自动生效。

### 第一步：准备“进度锚点”目录结构 (必做)
无论你用什么 AI 工具，都请在你的项目根目录下，创建 `.docs` 文件夹，并在其中新建一个 `开发计划.md`。它是 AI 汇报进度和自我检查的“唯一真相来源”。

```bash
你的项目/
├── .docs/
│   └── 开发计划.md    <-- AI 回报进度和状态的唯一依据 (必不可少)
├── src/
└── ...
```

### 第二步：导入 AI 规则协议

根据你使用的代理 IDE，选择相应的生效方式：

#### 🟦 Cursor 
复制本仓库 `strict-ai-workflow.md` 的内容，放入你项目根目录的 **`.cursorrules`** 文件中。
*(生效机制：Cursor 会在当前工作区的所有隐式 Prompt 中，被这套核心约束所主导。)*

#### 🌊 Windsurf 
复制本仓库 `strict-ai-workflow.md` 的内容，放入你项目根目录的 **`.windsurfrules`** 文件中。
*(生效机制：Windsurf 的 Cascade 流水线将严格阅读并顺着该文件里的打钩指引工作。)*

#### 🤖 Cline / Roo Code (VS Code 插件)
将 `strict-ai-workflow.md` 复制并重命名为 **`.clinerules`** 或放在 **`.roo/rules.md`** 中。
*(提示：此类自主性极强的 Agent 搭配本工作流，能极为直观地展现其自动修补文档的自我管理特性。)*

#### ♾️ GitHub Copilot / ChatGPT / 通用平台
- 将本仓库的核心文本作为 **"Custom Instructions (自定义系统指令)"** 喂入系统要求中，搭配配套的 markdown 模板使用。

---

## 🛠️ 标准工作流演示 (How it works)

当你配置完成并向 AI 发起新需求时，AI 将严格遵守以下循环机制：

1. **构思方案先于代码**：接到新工作，AI 必须先打开 `.docs/开发计划.md` 在其中分解和更新子任务表。
2. **最小可运行验证 (MVP)**：每完成一个子任务，AI 必须立刻进行独立的最小闭环验证（写测试脚本或要求进行 `curl` 验证）。
3. **拒绝带着 Bug 推进**：如果上一步测试未通过，必须优先排查当前的小范围错误代码，绝不可将错误雪球滚入下一个模块。
4. **进度打勾同步**：测试通过后，AI 会立刻向 `.docs/开发计划.md` 写入更新，将任务标记为 `[x] 已完成`。作为人类，你的进度管理一语了然。

---

## 📜 查阅规则底层实现

你可以点击下方直接浏览这套工作流的 Prompt 源码和底层逻辑约束：

👉 **[点击这里查看完整的内核规则约定 (strict-ai-workflow.md)](./strict-ai-workflow.md)**

---

## 🤝 参与贡献 (Contributing)

欢迎提交 Issue 或 PR！我们非常欢迎你分享：
- 补充在其他新型 AI 工具中（如 Aider, Trae 等）适配本工作流的方法
- 贡献逻辑更严密的、适用于其他特殊细分领域的 `开发计划.md` 进度模版

## 📄 License

[MIT License](LICENSE)
