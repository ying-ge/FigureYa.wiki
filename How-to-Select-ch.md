# 怎样选择 FigureYa 模块？

FigureYa 提供了 300+ 个绘图模块，覆盖表达谱、免疫、生存、单细胞等多种分析场景。模块多了，选哪个就成了难题——光看名字很难判断哪个模板适合自己的数据和研究问题。

**推荐使用 [Scientific Figure Library (SFL)](https://github.com/xuzhougeng/ScientificFigureLibrary)**，它是专为解决"选对模板"而生的工具。

---

## 为什么需要 SFL？

| 痛点 | SFL 怎么解决 |
|---|---|
| 300+ 模块逐个阅读 .Rmd 才能判断 | 搜索 → 浏览缩略图 → 精确预览，几秒锁定候选 |
| 名字相似但用途不同的模块容易选错 | commit 固定的 319 个模块索引，每个模块有场景、输入契约、依赖说明 |
| 下载了模板发现不合适，浪费时间 | 精确预览确认后再材料化，不浪费 |
| 不确定模板要什么数据格式 | 每个模块有数据画像和输入契约描述 |

---

## SFL 是什么？

[Scientific Figure Library](https://github.com/xuzhougeng/ScientificFigureLibrary) 是一个本机优先的 MCP 服务和 App，内置 FigureYa 模块检索 Provider。它不执行绘图代码，只做四件事：

1. **搜索**：用你的绘图目标（如"火山图""PCA""生存曲线"）检索 FigureYa 模块
2. **浏览缩略图**：查看候选模块的缩略图，直观判断风格是否合适
3. **精确预览**：对选中的模块做精确预览，确认数据格式和输出效果
4. **材料化**：确认后把模板文件写入你的项目目录，附带 lock 文件记录版本

---

## 如何使用？

### 安装

前往 [SFL Releases 页面](https://github.com/xuzhougeng/ScientificFigureLibrary/releases) 下载对应宿主的插件：

| 你使用的工具 | 安装方式 |
|---|---|
| Wisp Science | 下载 wisp 插件 ZIP → Settings → Plugins |
| Codex | 下载 codex 插件 ZIP |
| Claude Code | 下载 claude 插件 ZIP |
| Cursor | 下载 cursor 插件 ZIP，解压到 ~/.cursor/plugins/local/figure-library/ |
| 独立使用 | 下载对应平台的本地客户端（macOS/Windows/Linux） |

安装后首次启动需要绑定两个目录：
- **全局 Library**：SFL 存储检索索引和缓存的位置
- **本地工作区**：材料化模板写入的项目目录

### 选择模块的流程

```
描述你的绘图目标
      ↓
SFL 搜索 FigureYa 模块 → 返回候选列表 + 缩略图
      ↓
浏览缩略图 → 缩小范围
      ↓
精确预览选中的模块 → 确认数据格式和效果
      ↓
用户确认 → 材料化到项目目录
      ↓
在 Wisp Science 中运行材料化的模板
```

### 示例

在 Wisp Science 中安装 SFL 插件后，直接对 AI 说：

> "我想画一个火山图，展示差异表达基因，有标注"

SFL 会自动搜索 FigureYa 中匹配的模块（如 FigureYa59volcanoV2），返回缩略图供你浏览，精确预览确认后把模板写入你的项目。

---

## SFL 的设计原则

- **不执行绘图代码**：SFL 只检索、预览、材料化，绘图由你的 R/Python 环境完成
- **commit 固定身份**：每个模块绑定 FigureYa 仓库的特定 commit，可追溯
- **不画替代图**：材料化失败时终端停止，绝不自动画一张替代图
- **保留 FigureYa 许可**：FigureYa 衍生内容保留 CC BY-NC-SA 4.0，引用了 iMetaMed 论文

---

## 更多 SFL 相关信息

- 📦 [SFL GitHub 仓库](https://github.com/xuzhougeng/ScientificFigureLibrary)
- 📖 [SFL 协议文档](https://github.com/xuzhougeng/ScientificFigureLibrary/blob/main/docs/PROTOCOL.md)
- 🔧 [SFL 快速开始](https://github.com/xuzhougeng/ScientificFigureLibrary/blob/main/docs/QUICKSTART.md)
- 🌐 SFL 也收录在 [FigureYa 生态系统](https://github.com/ying-ge/FigureYa/wiki/Ecosystem-ch) 页面

---

## 其他选择方式

如果不使用 SFL，也可以：

1. **浏览图库**：在 [FigureYa 图库](https://ying-ge.github.io/FigureYa/)（中国用户可用 [figureya.online](https://figureya.online/)）通过缩略图查找模块
2. **按分类浏览**：FigureYa 模块按编号组织，大致分类可参考仓库目录结构
3. **让 AI 帮你选**：在 Wisp Science 中直接描述需求，让 AI 从 FigureYa 模块中推荐

> 但以上方式都不如 SFL 系统化——SFL 的搜索 + 精确预览 + 材料化流程是目前最可靠的选图方案。