# How to Choose a FigureYa Module?

FigureYa offers 300+ plotting modules covering expression profiling, immune analysis, survival analysis, single-cell, and more. With so many modules, choosing the right one becomes a challenge — names alone rarely tell you whether a template fits your data and research question.

---

## Option 1: Gallery Website Search (Simplest)

Open the FigureYa gallery website and search directly — this is the fastest way to find modules:

- 🔗 **FigureYa Gallery**: [https://ying-ge.github.io/FigureYa/](https://ying-ge.github.io/FigureYa/)
- 🇨🇳 **China Mirror**: [https://figureya.online/](https://figureya.online/) (faster for users in China)

### How to Use

1. **Keyword search**: Type a keyword, gene name, or R package name (e.g., `volcano`, `survival`, `ggplot2`) in the search box to filter modules in real time.
2. **Filter by visualization type**: Click category buttons to browse by chart type, including:
   - ○ Circular
   - ∞ Network
   - • Scatter
   - ↔ Correlation
   - ◇ PCA
   - ▷ Survival
   - … and more
3. **Browse thumbnails**: Each module has a thumbnail showing the output — judge at a glance whether it fits your needs.
4. **Download a single module**: **Hover your mouse over a thumbnail** — a download option for that module will appear. Click to download, no need to clone the entire repo.

> 💡 Gallery search is the first step — find candidate modules here, then decide whether to download or verify further.

---

## Option 2: SFL (Most Systematic)

For a more systematic approach integrated with AI coding environments, use [Scientific Figure Library (SFL)](https://github.com/xuzhougeng/ScientificFigureLibrary).

### Why SFL?

| Pain point | How SFL solves it |
|---|---|
| After finding candidates on the gallery, still need to confirm data format | SFL provides exact preview to confirm data format and output |
| Modules with similar names but different uses | Commit-pinned index of 319 modules, each with use case, input contract, and dependencies |
| Downloading a template only to find it doesn't fit | Exact preview before materialization — no wasted effort |
| Need to use templates directly in AI tools | Materialization writes templates into your project with a lock file |

### What Is SFL?

[Scientific Figure Library](https://github.com/xuzhougeng/ScientificFigureLibrary) is a local-first MCP server and App with a built-in FigureYa module search Provider. It does not execute plotting code — it does four things:

1. **Search**: Retrieve FigureYa modules using your plotting goal (e.g., "volcano plot", "PCA", "survival curve")
2. **Browse thumbnails**: View candidate module thumbnails to visually judge style fit
3. **Exact preview**: Preview the selected module to confirm data format and output
4. **Materialize**: Write the template file into your project directory with a lock file recording the version

### Install

Visit the [SFL Releases page](https://github.com/xuzhougeng/ScientificFigureLibrary/releases) and download the plugin for your host:

| Your tool | Install method |
|---|---|
| Wisp Science | Download wisp plugin ZIP → Settings → Plugins |
| Codex | Download codex plugin ZIP |
| Claude Code | Download claude plugin ZIP |
| Cursor | Download cursor plugin ZIP, extract to ~/.cursor/plugins/local/figure-library/ |
| Standalone | Download the local client for your platform (macOS/Windows/Linux) |

On first launch, bind two directories:
- **Global Library**: where SFL stores its search index and cache
- **Local workspace**: the project directory where materialized templates are written

### The Selection Workflow

```
Describe your plotting goal
      ↓
SFL searches FigureYa modules → returns candidates + thumbnails
      ↓
Browse thumbnails → narrow down
      ↓
Exact preview the selected module → confirm data format and output
      ↓
User confirms → materialize to project directory
      ↓
Run the materialized template in Wisp Science
```

### Example

After installing the SFL plugin in Wisp Science, simply tell the AI:

> "I want a volcano plot showing differentially expressed genes with labels"

SFL searches FigureYa for matching modules (e.g., FigureYa59volcanoV2), returns thumbnails for you to browse, and after exact preview confirmation, writes the template into your project.

### SFL Design Principles

- **No code execution**: SFL only searches, previews, and materializes — plotting is done by your R/Python environment
- **Commit-pinned identity**: Each module is bound to a specific commit in the FigureYa repo, fully traceable
- **No substitute plots**: On materialization failure, SFL stops — it never auto-generates a replacement figure
- **Respects FigureYa license**: FigureYa-derived content retains CC BY-NC-SA 4.0; the iMetaMed paper is cited

### More about SFL

- 📦 [SFL GitHub Repository](https://github.com/xuzhougeng/ScientificFigureLibrary)
- 📖 [SFL Protocol Documentation](https://github.com/xuzhougeng/ScientificFigureLibrary/blob/main/docs/PROTOCOL.md)
- 🔧 [SFL Quickstart](https://github.com/xuzhougeng/ScientificFigureLibrary/blob/main/docs/QUICKSTART.md)
- 🌐 SFL is also listed on the [FigureYa Ecosystem](https://github.com/ying-ge/FigureYa/wiki/Ecosystem-en) page

---

## Comparison

| | Gallery Website | SFL |
|---|---|---|
| **Simplicity** | ⭐⭐⭐ Simplest, just open a webpage | ⭐⭐ Requires plugin install |
| **Search method** | Keyword + visualization type filter | Natural language plotting goal |
| **Preview** | Thumbnail browse | Thumbnail + exact preview |
| **Data format check** | Download and inspect yourself | Exact preview before materialization |
| **AI tool integration** | None | Native Wisp/Codex/Claude/Cursor integration |
| **Version tracking** | None | Commit-pinned + lock file |
| **Best for** | Quick candidate discovery | Systematic selection + AI workflow |

> 💡 **Recommended workflow**: Start with the gallery website to quickly find candidate modules → if you need more systematic verification or AI tool integration, use SFL for exact preview and materialization.