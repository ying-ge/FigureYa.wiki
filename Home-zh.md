# 欢迎来到 FigureYa 的 Wiki

FigureYa 是一个标准化的可视化框架，旨在提升生物医学数据的解释和研究效率。本项目提供了 FigureYa 文稿中所有的输入文件、分析代码和结果。

---

### 🔎 交互式结果浏览器

FigureYa 的所有生成报告均托管在专属网页上，并支持强大的全文搜索功能。

访问网址：[FigureYa 网站](https://ying-ge.github.io/FigureYa/)

#### 使用搜索功能
页面顶部的搜索框是主要功能，您可以进行全文搜索以快速定位相关信息：
- 显示关键词出现的上下文片段。
- 提供直接链接到包含关键词的具体 FigureYa 报告。

例如，您可以搜索特定的函数名称、R 包、分析标题或图表。

#### 手动浏览
您也可以通过点击页面上的缩略图和 HTML 链接，手动浏览每个 FigureYa 文件夹中的报告。

---

### 📦 获取代码和数据

您可以通过以下两种方式访问 FigureYa 的文件：

#### 1. 下载离线使用
FigureYa 的所有模块均以单独压缩的 zip 文件形式提供，便于离线使用：
- 前往[FigureYa-compressed仓库](https://github.com/ying-ge/FigureYa-compressed)。
- 找到所需模块对应的 zip 文件（例如 `FigureYa123mutVSexpr.zip`）。
- 点击文件并选择“下载”。

##### 文件可用性说明：
- [all_included.txt](https://github.com/ying-ge/FigureYa/blob/main/.github/docs/all_included.txt) 包含所有 FigureYa 模块的完整列表。
- 如果某些模块未列在 [all_included.txt](https://github.com/ying-ge/FigureYa/blob/main/.github/docs/all_included.txt) 中，表示其输入文件超出了 GitHub 文件大小限制。
  - 对于这些较大的文件：某些 `.Rmd` 文件会包含直接下载数据文件的链接。
  - 无法直接下载的文件，请访问百度云获取资源（具体链接请见报告）。

#### 2. 在线浏览代码和文件
您可以直接在仓库主页面的文件浏览器中查看代码、输入和输出文件。

---

### 📁 FigureYa 目录结构

每个 FigureYa 目录都遵循一致的结构：

#### 核心文件
- `*.Rmd`：主要的分析和绘图代码。
- `*.html`：由 R Markdown 文件生成的报告。
- `install_dependencies.R`：自动运行以设置所需环境的脚本。

#### 输入文件
- `easy_input_*`：主要数据/参数（例如 `easy_input_data.csv`）。
- `example.png`：指定图表样式/布局的参考图片。

#### 输出文件
- `*.pdf`：矢量图形结果（可编辑，适用于出版）。
- `output_*`：文本/表格输出（例如 `output_results.txt`）。

##### 示例目录结构（FigureYa59volcanoV2）
```
FigureYa59volcanoV2/
├── FigureYa59volcanoV2.Rmd          # 主分析脚本
├── install_dependencies.R           # 自动依赖安装脚本
├── FigureYa59volcanoV2.html         # HTML 报告
├── easy_input_limma.csv             # 输入数据
├── easy_input_selected.csv          # 输入数据
├── Volcano_classic.pdf              # 矢量图 (PDF)
├── Volcano_advanced.pdf             # 矢量图 (PDF)
└── example.png                      # 图表样式参考
```

---

### ✍️ 使用和引用

FigureYa 项目遵循 **知识共享署名-非商业性-相同方式共享 4.0 国际许可协议**。

如果您在研究中使用了此项目，请引用以下出版物：
- Xiaofan Lu, et al. (2025). *FigureYa: A Standardized Visualization Framework for Enhancing Biomedical Data Interpretation and Research Efficiency*. iMetaMed. https://doi.org/10.1002/imm3.70005

我们将在最终出版后添加预格式化的 BibTeX 条目。

---

### 🌱 FigureYa 生态系统

FigureYa 社区开发了许多基于本项目的扩展工具。  
访问我们的生态系统页面，发现更多相关工具或贡献您的作品！

该生态系统包括各种智能扩展和可视化插件，旨在赋能研究和数据分析。

---

### 🤝 持续更新

FigureYa 正在持续改进现有模块并新增功能。我们欢迎有兴趣的贡献者加入 FigureYa 的开发！  
如需更多信息，请通过微信联系我们。

---