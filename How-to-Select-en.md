# How to Choose a FigureYa Module?

FigureYa offers 300+ plotting modules covering expression profiling, immune analysis, survival analysis, single-cell, and more. With so many modules, choosing the right one becomes a challenge — names alone rarely tell you whether a template fits your data and research question.

**We recommend [Scientific Figure Library (SFL)](https://github.com/xuzhougeng/ScientificFigureLibrary)**, a tool built specifically to solve the "which template?" problem.

---

## Why SFL?

| Pain point | How SFL solves it |
|---|---|
| Reading 300+ .Rmd files one by one to decide | Search → browse thumbnails → exact preview in seconds |
| Modules with similar names but different uses | Commit-pinned index of 319 modules, each with use case, input contract, and dependencies |
| Downloading a template only to find it doesn't fit | Exact preview before materialization — no wasted effort |
| Unsure what data format a template needs | Each module has a data profile and input contract |

---

## What Is SFL?

[Scientific Figure Library](https://github.com/xuzhougeng/ScientificFigureLibrary) is a local-first MCP server and App with a built-in FigureYa module search Provider. It does not execute plotting code — it does four things:

1. **Search**: Retrieve FigureYa modules using your plotting goal (e.g., "volcano plot", "PCA", "survival curve")
2. **Browse thumbnails**: View candidate module thumbnails to visually judge style fit
3. **Exact preview**: Preview the selected module to confirm data format and output
4. **Materialize**: Write the template file into your project directory with a lock file recording the version

---

## How to Use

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

---

## SFL Design Principles

- **No code execution**: SFL only searches, previews, and materializes — plotting is done by your R/Python environment
- **Commit-pinned identity**: Each module is bound to a specific commit in the FigureYa repo, fully traceable
- **No substitute plots**: On materialization failure, SFL stops — it never auto-generates a replacement figure
- **Respects FigureYa license**: FigureYa-derived content retains CC BY-NC-SA 4.0; the iMetaMed paper is cited

---

## More about SFL

- 📦 [SFL GitHub Repository](https://github.com/xuzhougeng/ScientificFigureLibrary)
- 📖 [SFL Protocol Documentation](https://github.com/xuzhougeng/ScientificFigureLibrary/blob/main/docs/PROTOCOL.md)
- 🔧 [SFL Quickstart](https://github.com/xuzhougeng/ScientificFigureLibrary/blob/main/docs/QUICKSTART.md)
- 🌐 SFL is also listed on the [FigureYa Ecosystem](https://github.com/ying-ge/FigureYa/wiki/Ecosystem-en) page

---

## Other Ways to Choose

If you don't use SFL, you can also:

1. **Browse the gallery**: Find modules by thumbnail on the [FigureYa Gallery](https://ying-ge.github.io/FigureYa/) (users in China can use [figureya.online](https://figureya.online/) for faster access)
2. **Browse by category**: FigureYa modules are organized by number; the repo directory structure gives a rough classification
3. **Ask the AI**: In Wisp Science, describe your needs and let the AI recommend FigureYa modules

> However, none of the above is as systematic as SFL — its search + exact preview + materialization workflow is currently the most reliable way to choose the right template.