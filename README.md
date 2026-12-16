# Gene-Expression

## Overview
This project analyzes synthetic RNA-seq count data across 600 genes in three control (`control_1`–`control_3`) and three treated (`treated_1`–`treated_3`) samples to normalize expression levels, assess sample clustering, test differential expression, and highlight the top up- and down-regulated genes[cite: 10].

## Repository Contents
* **Notebook:** Your saved Google Colab notebook (`.ipynb`) containing the normalization, statistical testing, plotting, and table-generation code
* **Input Data:** `gene-expression-counts-sample.csv` (600 genes across 3 control and 3 treated samples)[cite: 10]
* **Visualizations:**
  * PCA plot of normalized samples (`pca_samples.png`)
  * Sample-to-sample correlation heatmap (`sample_correlation_heatmap.png`)
  * Volcano plot of differential expression (`volcano_plot.png`)
* **Top Gene Tables:** `top20_upregulated.csv` and `top20_downregulated.csv` (and/or full results CSV)

## Workflow Summary
1. **Normalization & Quality Check:** Calculated Counts Per Million (CPM) per sample and applied `log2(CPM + 1)` transformation, then checked sample grouping and similarity using PCA and a correlation heatmap[cite: 10].
2. **Differential Expression Testing:** Compared treated vs. control samples per gene using fold change / `log2` fold change and a two-sample t-test, followed by Benjamini-Hochberg false discovery rate (`padj`) adjustment[cite: 10].
3. **Cut-Offs, Volcano Plot & Top 20 Lists:** Visualized significance vs. fold change in a volcano plot and extracted the top 20 up-regulated and top 20 down-regulated genes[cite: 10].

## Cut-Off Rationale
* **Adjusted p-value (`padj_bh`) threshold:** *[e.g., `padj_bh < 0.05` — controls the expected false discovery rate at 5% across 600 simultaneous gene tests]*[cite: 10].
* **Fold-change / `log2` fold-change threshold:** *[e.g., `|log2FC| >= 1.0`, corresponding to at least a 2-fold change — filters out small shifts while retaining biologically meaningful changes; adjust if `cutoffs_guide.md` specifies another value]*[cite: 10, 11].

## Key Observations
* *[Add 2–3 short notes from your outputs: e.g., whether control and treated samples separate cleanly in PCA/heatmap, how many genes pass your cut-offs, and notable top up- or down-regulated genes.]*
