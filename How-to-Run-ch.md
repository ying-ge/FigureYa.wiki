# 怎样用 Wisp Science 运行 FigureYa

> **更新（2025）**：本页原为 VS Code 配置教程。现在推荐使用 [Wisp Science](https://github.com/xuzhougeng/wisp-science)——它内置 R 和 Python 内核，无需手动配置扩展和路径，开箱即用。

---

### 1. 安装 Wisp Science

1. **下载安装**：
   - 前往 [Wisp Science 下载页](https://github.com/xuzhougeng/wisp-science#get-started)，选择操作系统和处理器。
   - macOS 为签名公证的 .dmg，Windows 为签名 MSI，Linux 为 .deb / AppImage。

2. **安装 R**（如尚未安装）：
   - Wisp Science 需要系统已安装 R。前往 [R 官网](https://www.r-project.org/) 下载安装。

3. **添加模型**：
   - 打开 Wisp Science → Settings → Models，添加你的模型（支持 OpenAI 兼容和 Anthropic 模型）。
   - 也可以打开内置演示项目（无需 API Key）先体验。

---

### 2. 获取 FigureYa

**方式一：在 Wisp Science 中用自然语言获取**（最简单）

直接在 Wisp Science 的聊天窗口对 AI 说：

> "帮我克隆 FigureYa 仓库"

AI 会自动执行 `git clone`，完成后 FigureYa 就在你的项目目录里了。如果只需某个模块，也可以说：

> "帮我下载 FigureYa59volcanoV2 这个模块"

**方式二：用 Git 克隆**

在 Wisp Science 的终端中运行：
```bash
git clone https://github.com/ying-ge/FigureYa.git
```

**方式三：下载 ZIP**

前往 [FigureYa 仓库](https://github.com/ying-ge/FigureYa)，点击 Code → Download ZIP，解压到项目目录。

**方式四：Fork 后克隆你自己的副本**

详见 [为什么要 Fork](https://github.com/ying-ge/FigureYa/wiki/Why-Fork-ch)。

**方式五：从图库网站下载单个模块**

如果你只需要某一个 FigureYa 模块，无需克隆整个仓库：

1. 打开 [FigureYa 图库](https://ying-ge.github.io/FigureYa/)，浏览缩略图找到你需要的模块。
2. **将鼠标悬停在缩略图上**，会出现该模块对应的下载选项，点击即可下载单个模块文件。
3. 下载后放入你的项目目录即可使用。

> 🇨🇳 **中国用户加速**：如果 GitHub 下载速度慢，可以使用镜像站 [https://figureya.online/](https://figureya.online/)，操作方式相同，速度更快。

---

### 3. 运行 FigureYa 模块

#### 方式一：让 AI 直接运行（推荐）

在 Wisp Science 中打开 FigureYa 项目，直接对 AI 说：

> "运行 FigureYa59volcanoV2 这个模块"

AI 会：
1. 读取模块的 .Rmd 文件
2. 在内置 R 内核中运行
3. 输出图表和结果
4. 记录运行历史

#### 方式二：手动运行代码

1. 在 Wisp Science 中打开 .Rmd 文件
2. AI 可以帮你逐块运行代码，或直接渲染整个文件：
   ```R
   rmarkdown::render("FigureYa59volcanoV2.Rmd")
   ```
3. 变量和输出在对话间持久保留，无需反复加载。

---

### 4. 为什么比 VS Code 更好用？

| 在 VS Code 中需要手动做的事 | 在 Wisp Science 中 |
|---|---|
| 安装 R 扩展、Code Runner、Markdown 插件 | 内置 R 内核，无需安装扩展 |
| 配置 R 路径（r.rterm.windows 等） | 自动检测，或 Settings 中一键设置 |
| 手动设置工作路径 setwd() | 项目根目录即工作目录 |
| AI 只能聊天，不能操作文件 | AI 直接读写文件、运行代码、出图 |
| 出错后无法回退 | 可撤销某轮对话的文件编辑 |
| 需单独安装 Python 环境做混合分析 | Python 和 R 内核共存，变量跨语言 |

---

### 5. 常见问题

- **R 未检测到？**
  - 在 Settings 中检查 R 解释器路径，或用 `which R` 确认安装位置。

- **缺少 R 包？**
  - 直接让 AI 安装：对 AI 说"安装这个模块需要的 R 包"。

- **想用远程服务器跑？**
  - 在 Settings → Compute 中注册 SSH 主机，可将长时间运行的任务提交到远程。

---

### 下一步

- 🎯 不知道选哪个模块？[怎样选择 FigureYa 模块](https://github.com/ying-ge/FigureYa/wiki/How-to-Select-ch)
- 📖 了解为什么推荐 Wisp Science：[为什么推荐 Wisp Science](https://github.com/ying-ge/FigureYa/wiki/Why-VS-Code-ch)
- 🍴 Fork 你的 FigureYa 副本：[为什么要 Fork](https://github.com/ying-ge/FigureYa/wiki/Why-Fork-ch)
- 🌐 在线运行 FigureYa：[可在线运行的 FigureYa](https://github.com/ying-ge/FigureYa/wiki/Actions-ch)

> **历史说明**：如果你仍在使用 VS Code，[原来的配置指南](https://github.com/ying-ge/FigureYa/wiki/How-to-Run-en) 仍可作为参考。