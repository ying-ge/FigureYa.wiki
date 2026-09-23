# 为什么推荐使用 Wisp Science？

> **更新（2025）**：本页最初推荐 VS Code，因为它的 AI 聊天界面（如 Copilot Chat）让新手能边写代码边问 AI。一年过去了，[Wisp Science](https://github.com/xuzhougeng/wisp-science) 把这个理念做到了极致——它不只是编辑器里嵌一个 AI，而是专为科研计算设计的 AI 研究工作台。现在我们推荐使用 Wisp Science 来运行 FigureYa。

---

## 从 VS Code 到 Wisp Science

当初推荐 VS Code 而不是 RStudio，核心理由是：**AI 辅助让新手不再被语法和配置卡住**。Wisp Science 在此基础上更进一步：

| 当初推荐 VS Code 的理由 | Wisp Science 的进化 |
|---|---|
| 右侧可以集成聊天界面 | AI 原生内置，不只是聊天，而是能直接读写文件、运行代码、管理项目 |
| 多语言支持（R、Python 等） | 内置 Python 和 R 持久内核，变量跨单元格保留，无需反复加载 |
| 需要手动安装扩展和配置 | 开箱即用：自带 MCP 生物信息工具（PubMed、GEO 等 ~80 个数据库）、SSH/WSL/GPU 远程计算 |
| AI 只能回答问题 | AI 能直接执行完整分析流程：检索数据 → 写代码 → 出图 → 记录决策 |

---

## Wisp Science 的核心优势

### 1. AI 原生科研工作台
- **自带模型接入**：支持 OpenAI 兼容和 Anthropic 模型，也可驱动 Codex / Claude Code。
- **不只是聊天**：Agent 能读写项目文件、运行 shell、加载可复用 Skills（SKILL.md），审批门默认开启。
- **项目记忆**：重启后完整历史恢复，可撤销某轮对话的文件编辑，用 `@` 引用文件、`#` 搜索历史会话、`/` 调用技能。

### 2. 持久 Python/R 内核
- 每个对话有独立内核，变量跨单元格和跨轮次保留。
- 并行对话互不干扰。

### 3. 远程计算支持
- 注册本地、WSL、SSH 主机一次即可。
- 可探测硬件、提交长时间运行任务并查看实时日志。

### 4. 为科研而设计
- 内置 PubMed、GEO 等 ~80 个科学数据库的 MCP 工具。
- 离线预览 Notebook、PDF、Office 文件和图片。
- 隔离探索空间：尝试新方向不影响主线。
- 发表工作区：冻结稿件修订为可验证的证据胶囊。

### 5. 本地优先，数据自主
- 你的数据、对话和凭证留在你的机器上。
- 不在后台同步；加密的手动同步和项目传输由你控制。

---

## 下载与安装

前往 [Wisp Science 下载页](https://github.com/xuzhougeng/wisp-science#get-started)，选择操作系统和处理器：

| 平台 | 安装包 |
|---|---|
| Windows | 签名 MSI / NSIS |
| macOS | 签名公证 .dmg（Apple Silicon + Intel） |
| Linux | .deb / AppImage（x86_64 + aarch64） |

安装后打开内置演示项目（无需 API Key）即可体验完整的 RNA-seq 分析流程。然后在 Settings → Models 中添加模型，开始你的项目。

---

## 与 RStudio / VS Code 的对比

| 特性 | RStudio | VS Code + AI 插件 | Wisp Science |
|---|---|---|---|
| **默认支持 R** | 是 | 需安装扩展 | 内置 R 内核 |
| **默认支持 Python** | 有限 | 需安装扩展 | 内置 Python 内核 |
| **AI 辅助** | 无 | 聊天界面 | 原生 Agent，能读写文件、运行代码 |
| **多语言支持** | R、Python | 多语言 | R、Python + MCP 科学数据库 |
| **持久内核** | 仅 R | 无 | Python 和 R 跨轮次持久 |
| **远程计算** | 无 | 无 | SSH / WSL / GPU |
| **项目记忆** | 无 | 无 | 完整历史、可撤销 |
| **数据库集成** | 无 | 无 | ~80 个科学数据库 |

---

## 下一步

- 📥 下载 [Wisp Science](https://github.com/xuzhougeng/wisp-science)
- 📖 阅读快速上手：[Quick Start](https://github.com/xuzhougeng/wisp-science#get-started)
- ▶️ 如何在 Wisp Science 中运行 FigureYa，见 [怎样用 Wisp Science 运行 FigureYa](https://github.com/ying-ge/FigureYa/wiki/How-to-Run-ch)

> **历史说明**：如果你仍在使用 VS Code，原来的指南仍可参考，但强烈建议升级到 Wisp Science 以获得完整的 AI 科研体验。