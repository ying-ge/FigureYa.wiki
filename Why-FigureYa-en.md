# AI Can Write Code — Why Use FigureYa?

> **One-line answer**: AI can write code, but AI doesn't guarantee the code is correct. Every FigureYa module is written by domain experts and validated by the community — it has authorship and peer review. What you get is not "code that looks like it works," but a verified analysis pipeline.

---

## Three Problems with AI-Generated Code

### 1. Too Many Tools, No Way to Choose

Bioinformatics visualization involves hundreds of R packages: `ggplot2`, `pheatmap`, `ComplexHeatmap`, `survminer`, `clusterProfiler`, `ggtree`, `circlize` … each with countless parameters.

You ask an AI "draw a volcano plot" and it gives you code — but what package did it choose? Are the parameters correct? Is the statistical method appropriate? **The AI won't tell you "I chose this package because this paper used it." It just picks something that looks reasonable.**

Every FigureYa module clearly documents: which packages are used, why they were chosen, how parameters are set — because **it was written by someone who has actually done omics analysis.**

### 2. Results May Be Unreliable

AI-generated code has a hidden risk: **the code runs, but the result is wrong.**

- Wrong statistical test (using t-test when Wilcoxon is needed)
- Inappropriate normalization
- Default plot parameters that mislead (e.g., y-axis not starting at 0)
- Missing multiple-testing correction

These errors don't produce warnings — the code "works" but **the conclusions are wrong.** You might make downstream decisions based on incorrect results and waste time before discovering the error.

FigureYa modules have been tested by the community — **not just "can it run," but "is the output correct."**

### 3. No One Is Accountable for the Results

AI-generated code has **no one to hold accountable** for the results. When something goes wrong, the AI won't tell you where the error might be or whether the result is trustworthy.

FigureYa has:
- **Authorship**: Each module's .Rmd file records the author and source
- **Community validation**: 2,870+ users have used it; issues are reported and fixed via GitHub Issues
- **Paper citation**: FigureYa is published in iMetaMed ([doi:10.1002/imm3.70005](https://doi.org/10.1002/imm3.70005)), the methodology was peer-reviewed
- **Version tracking**: Modules have commit history; every change is traceable

---

## FigureYa + AI = The Best Combination

FigureYa and AI are not substitutes — they complement each other:

| | Pure AI-Generated Code | FigureYa | FigureYa + AI |
|---|---|---|---|
| **Reliability** | No guarantee; may produce wrong results | Author-backed, community-validated | Built on verified modules |
| **Traceability** | No author; no one accountable | Has authors, commits, paper citation | Preserves source and citation |
| **Tool selection** | AI picks; you don't know why | Chosen by authors based on real experience | AI recommends from FigureYa with justification |
| **Flexibility** | Free to modify, but may introduce errors | Fixed template; needs R knowledge to modify | AI adapts verified templates to your data |
| **Learning curve** | Need to judge whether AI code is correct | Need to know R, change data paths | AI does the adapting; you describe needs |

### Recommended Workflow

```
You describe your needs and data
      ↓
AI recommends from 300+ FigureYa modules
      ↓
You confirm the right template (author-backed, community-validated)
      ↓
AI adapts it to your data (paths, column mapping, type conversion)
      ↓
Figure generation built on a verified module — results you can trust
```

> 💡 The key distinction: don't let AI write code from scratch — let AI **adapt on top of a verified FigureYa module.** Reliability comes from FigureYa; flexibility comes from AI.

---

## Where Does Trust Come From?

### Authors: Domain Experts

FigureYa modules are not AI-generated templates — they are written by **people who have actually done omics research:**
- Each module corresponds to a real analysis scenario (e.g., pan-cancer immune infiltration, single-cell cell-type annotation, survival curve comparison)
- Parameter choices in the code are based on real data debugging experience, not default-value stacking
- Authorship is recorded in .Rmd files

### Quality Control: Multi-Layer Validation

| Layer | Mechanism |
|---|---|
| Author self-test | Each module runs successfully with example data before submission |
| Community use | 2,870+ users, 323 crowdfunded modules, used in real projects |
| Issue tracking | GitHub Issues publicly records problem reports and fixes |
| Peer review | FigureYa paper published in iMetaMed; methodology reviewed by referees |
| Version tracking | Git commit history; every change is traceable |

### Paper: A Citable Academic Output

> Lu, X. et al. (2025). FigureYa: A Standardized Visualization Framework for Enhancing Biomedical Data Interpretation and Research Efficiency. *iMetaMed*, 1, e70005. [https://doi.org/10.1002/imm3.70005](https://doi.org/10.1002/imm3.70005)

When you use a FigureYa module, you can cite this paper in your methods section — **giving your visualization approach a traceable academic basis.** AI-generated code cannot provide this kind of scholarly backing.

---

## Next Steps

- 🎯 Not sure which module? [How to Choose a FigureYa Module](How-to-Select-en)
- ▶️ How to run? [How to Run FigureYa in Wisp Science](How-to-Run-en)
- 📖 Why Wisp Science? [Why We Now Recommend Wisp Science](Why-VS-Code-en)
- 🌐 Community ecosystem: [FigureYa Ecosystem](Ecosystem-en)