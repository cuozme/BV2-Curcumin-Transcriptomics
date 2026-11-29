# Transcriptomic Analysis of Curcumin-Associated Reversal of LPS-Induced Gene Expression in BV-2 Microglia

`Bioinformatics` `Transcriptomics` `Python` `Microarray` `Drug Response`

## Korean Summary | 프로젝트 요약

공개 전사체 데이터(GSE23639)를 활용하여 BV-2 미세아교세포에서 LPS에 의해 유도된 유전자 발현 변화와 Curcumin 병용 처리에 따른 발현 변화를 분석하였다.

GEO2R을 이용한 차등 발현 분석과 Python 기반 데이터 전처리, 비교 분석 및 시각화를 수행하였다. 이를 통해 LPS 처리 후 발현이 증가하고 Curcumin 병용 처리 후 발현이 감소한 11개의 후보 유전자를 선별하였다.

GO enrichment 분석에서는 LPS에 의한 선천면역 및 염증 관련 유전자 발현 증가를 확인하였다. 본 프로젝트는 Curcumin과 관련된 유전자 발현 조절 양상을 탐색하고 후속 연구 후보를 도출하는 것을 목적으로 한다.

---

## 1. Project Overview

Microglia are resident immune cells of the central nervous system and play an important role in neuroinflammatory responses. Lipopolysaccharide (LPS) is commonly used to induce inflammatory responses in experimental microglial models.

This project explores transcriptional changes associated with curcumin co-treatment in LPS-stimulated BV-2 microglial cells using publicly available microarray data.

### Research Objectives

- Identify differentially expressed genes (DEGs) following LPS stimulation.
- Investigate transcriptional changes associated with curcumin co-treatment.
- Identify candidate genes exhibiting opposite expression changes between the two comparisons.
- Explore the biological relevance of the identified candidates through Gene Ontology (GO) enrichment analysis.

## 2. Dataset

| Item | Description |
|---|---|
| Accession | GSE23639 |
| Source | NCBI Gene Expression Omnibus (GEO) |
| Organism | Mus musculus |
| Cell type | BV-2 microglial cells |
| Data type | Microarray |
| Total samples | 12 |
| Samples per group | 3 |

### Experimental Groups

| Group | Sample IDs |
|---|---|
| Control | GSM579953, GSM579957, GSM579961 |
| Curcumin | GSM579954, GSM579958, GSM579962 |
| LPS | GSM579955, GSM579959, GSM579963 |
| LPS + Curcumin | GSM579956, GSM579960, GSM579964 |

Two comparisons were selected for this project:

1. **LPS vs. Control:** Transcriptional response to LPS stimulation.
2. **LPS + Curcumin vs. LPS:** Transcriptional changes associated with curcumin co-treatment.

The curcumin-only group was not included in the current comparative analysis.

[Original dataset — GSE23639](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE23639)

## 3. Tools and Technologies

| Tool | Application |
|---|---|
| GEO2R | Differential expression analysis |
| Python | Data processing and comparative analysis |
| pandas | Data filtering, manipulation, and integration |
| NumPy | Numerical calculations |
| Matplotlib | Data visualization |
| Google Colab | Computational environment |
| ShinyGO 0.86.0 | GO enrichment analysis |

## 4. Analysis Workflow

```text
Public transcriptomic data (GSE23639)
                 |
       GEO2R differential analysis
                 |
    +------------+-------------+
    |                          |
LPS vs. Control      LPS + Curcumin vs. LPS
    |                          |
    +------------+-------------+
                 |
       Data preprocessing
          and DEG filtering
                 |
       Volcano plot visualization
                 |
       Probe-level data integration
                 |
       Reversal candidate selection
                 |
       Comparative visualization
                 |
       GO enrichment analysis
                 |
       Biological interpretation
```

## 5. Methods

### 5.1 Differential Expression Analysis

Differential expression analysis was performed using GEO2R.

The following thresholds were applied to identify differentially expressed probes:

- Adjusted p-value < 0.05
- Absolute log2 fold change ≥ 1

Probes were classified as upregulated or downregulated according to the direction of their logFC values.

### 5.2 Data Preprocessing

Data preprocessing was performed using Python and pandas.

- Probes without gene symbols were excluded from gene-level summaries.
- Duplicate gene symbols were identified.
- Representative probes were selected primarily based on the lowest adjusted p-value.
- Probe-level and unique gene symbol counts were reported separately.

### 5.3 Identification of Reversal Candidates

The two differential expression datasets were merged using probe IDs.

Reversal candidates were defined as probes satisfying the following conditions:

- Adjusted p-value < 0.05 in both comparisons.
- Absolute log2FC ≥ 1 in both comparisons.
- Opposite directions of logFC between the two comparisons.

Both possible reversal patterns were considered:

| Pattern | LPS vs. Control | LPS + Curcumin vs. LPS |
|---|---|---|
| Type A | Upregulated | Downregulated |
| Type B | Downregulated | Upregulated |

### 5.4 Quantification of Expression Reversal

Two exploratory metrics were calculated to describe the magnitude of expression reversal.

**Reversal percentage**

```text
Reversal (%) = (-logFC_cur / logFC_lps) × 100
```

**Estimated net logFC**

```text
Net logFC = logFC_lps + logFC_cur
```

A reversal percentage close to 100% indicates that the two logFC estimates approximately offset each other on the logarithmic scale.

An estimated net logFC close to zero suggests a smaller residual expression difference relative to the untreated control, assuming comparable preprocessing and expression scales.

These metrics are descriptive estimates and do not establish statistically significant restoration to untreated expression levels.

### 5.5 GO Enrichment Analysis

GO Biological Process enrichment analysis was performed using ShinyGO for three gene sets:

- LPS-upregulated genes (n = 633)
- Curcumin-associated DEGs (n = 18)
- Reversal candidate genes (n = 11)

An FDR threshold of 0.05 was applied to assess statistical significance.

## 6. Results

### 6.1 Differential Expression Analysis

| Comparison | DEG probes | Unique gene symbols | Upregulated genes | Downregulated genes |
|---|---:|---:|---:|---:|
| LPS vs. Control | 2,136 | 1,312 | 633 | 679 |
| LPS + Curcumin vs. LPS | 20 | 18 | 5 | 13 |

LPS stimulation was associated with substantial transcriptional changes, including increased expression of inflammation-related genes such as Il6, Csf3, and Ptgs2.

Curcumin co-treatment was associated with a smaller set of differentially expressed genes under the selected statistical thresholds.

<p align="center">
  <img src="figures/Volcano_LPS_vs_Control.png" width="48%">
  <img src="figures/Volcano_Curcumin_LPS_vs_LPS.png" width="48%">
</p>

<p align="center">
  <i>Figure 1. Volcano plots of LPS stimulation (left) and curcumin co-treatment (right).</i>
</p>

### 6.2 Identification of Reversal Candidates

A total of 45,018 probes were matched between the two differential expression datasets.

Among the 20 DEG probes identified in the curcumin co-treatment comparison, 14 were downregulated and 6 were upregulated.

Of the 14 downregulated probes, 12 also met the DEG criteria and showed increased expression in the LPS vs. Control comparison.

No probes exhibited the opposite reversal pattern (Type B).

After removing duplicate gene symbols, the 12 probes yielded 11 unique candidate genes.

| Selection step | Count |
|---|---:|
| Matched probes | 45,018 |
| Curcumin-associated DEG probes | 20 |
| Downregulated probes following curcumin co-treatment | 14 |
| Type A reversal probes | 12 |
| Type B reversal probes | 0 |
| Unique reversal candidate genes | 11 |

### 6.3 Comparative Analysis of Reversal Candidates

| Gene | LPS logFC | Curcumin logFC | Reversal (%) | Estimated net logFC |
|---|---:|---:|---:|---:|
| Tcstv3 | 3.14 | -3.06 | 97.45 | 0.08 |
| Ms4a4d | 4.19 | -4.11 | 97.99 | 0.08 |
| Fam3b | 3.47 | -3.38 | 97.33 | 0.09 |
| Tmem26 | 3.13 | -3.01 | 96.01 | 0.12 |
| Macc1 | 5.15 | -5.00 | 97.00 | 0.15 |
| Ms4a4c | 4.50 | -4.69 | 104.15 | -0.19 |
| Spats2l | 2.85 | -3.12 | 109.38 | -0.27 |
| Hck | 2.11 | -3.08 | 145.82 | -0.97 |
| Vnn3 | 2.65 | -3.87 | 146.19 | -1.22 |
| Isg20 | 5.40 | -3.62 | 67.06 | 1.78 |
| Edn1 | 6.06 | -3.99 | 65.90 | 2.07 |

*Values are rounded for presentation. Reversal percentages were calculated using the underlying logFC estimates.*

Tcstv3, Ms4a4d, Fam3b, Tmem26, and Macc1 exhibited reversal percentages close to 100%.

Hck and Vnn3 showed decreases following curcumin co-treatment that exceeded the magnitude of their estimated LPS-induced increases.

Isg20 and Edn1 exhibited partial reversal patterns.

![Gene Expression Reversal](figures/Gene_Expression_Reversal.png)

*Figure 2. Comparative logFC profiles of the 11 reversal candidate genes. Net logFC represents an estimated residual expression difference rather than a directly tested contrast.*

### 6.4 GO Enrichment Analysis

Significant enrichment of immune-related biological processes was observed among the 633 LPS-upregulated genes.

Representative enriched GO terms included:

| GO Biological Process | Gene count | Fold enrichment | FDR |
|---|---:|---:|---:|
| Innate immune response | 153 | 4.9 | 1.1E-62 |
| Response to bacterium | 114 | 4.8 | 3.9E-44 |
| Response to cytokine | 150 | 4.7 | 2.5E-59 |
| Defense response | 223 | 3.9 | 5.2E-76 |

These results are consistent with the expected immune response associated with LPS stimulation.

![GO Biological Process Enrichment](figures/LPS_Upregulated_GO_BP.png)

*Figure 3. GO Biological Process enrichment of LPS-upregulated genes.*

### Comparison of GO Enrichment Results

| Gene set | Input genes | Significant GO terms (FDR < 0.05) |
|---|---:|---|
| LPS-upregulated genes | 633 | Detected |
| Curcumin-associated DEGs | 18 | Not detected |
| Reversal candidates | 11 | Not detected |

Although no statistically significant GO terms were identified among the reversal candidates, Hck, Edn1, and Isg20 were associated with the same innate immune response GO term (fold enrichment = 5.01, FDR = 0.1229).

This observation was considered hypothesis-generating rather than statistically validated evidence of functional enrichment.

## 7. Biological Interpretation

Previous research has demonstrated that curcumin attenuates inflammatory responses in LPS-stimulated BV-2 microglia ([Jin et al., 2007](https://pubmed.ncbi.nlm.nih.gov/17883952/)).

Among the 11 reversal candidate genes, four were selected for biological interpretation based on their known functions.

| Gene | LPS logFC | Curcumin logFC | Biological relevance |
|---|---:|---:|---|
| Hck | +2.11 | -3.08 | Innate immune signaling and NLRP3 inflammasome activation |
| Isg20 | +5.40 | -3.62 | Interferon-mediated antiviral defense |
| Edn1 | +6.06 | -3.99 | Microglial inflammatory responses |
| Vnn3 | +2.65 | -3.87 | Pantothenate metabolism |

- **Hck:** A Src-family tyrosine kinase involved in innate immune signaling and LPS-induced inflammatory responses. ([Reference](https://pmc.ncbi.nlm.nih.gov/articles/PMC7523510/))
- **Isg20:** An interferon-stimulated gene encoding an exonuclease involved in antiviral defense. ([Reference](https://pubmed.ncbi.nlm.nih.gov/12594219/))
- **Edn1:** Encodes the precursor of endothelin-1, which has been implicated in proinflammatory microglial responses. ([Reference](https://pubmed.ncbi.nlm.nih.gov/32119570/))
- **Vnn3:** Encodes a pantetheinase involved in pantothenate metabolism. Its specific role in microglial inflammation remains unclear. ([NCBI Gene](https://www.ncbi.nlm.nih.gov/gene/26464))

The observed expression changes suggest that curcumin may modulate immune-related transcriptional responses in LPS-stimulated microglia.

However, these findings remain exploratory because GO enrichment of the reversal candidates was not statistically significant, and no experimental validation was performed.

## 8. Limitations

- Limited sample size of three samples per experimental group.
- Simplified representative probe selection rather than formal gene-level statistical inference.
- Potential statistical dependence between contrasts sharing the LPS group.
- No direct differential expression analysis between the LPS + Curcumin group and the untreated control group.
- Curcumin-only treatment was not analyzed.
- No statistically significant GO enrichment among curcumin-associated DEGs or reversal candidates.
- No independent experimental validation at the transcript or protein level.
- Consistency of preprocessing between GEO2R exports requires further verification.
- Effective GO background application and gene mapping rates require further verification.

The identified reversal candidates should therefore be interpreted as exploratory findings requiring additional statistical and biological validation.

## 9. Conclusion

This project applied a bioinformatics workflow integrating public transcriptomic data, differential expression analysis, Python-based data processing, visualization, and functional enrichment analysis.

A total of 11 candidate genes exhibiting opposite expression changes following LPS stimulation and curcumin co-treatment were identified.

GO enrichment analysis demonstrated significant overrepresentation of immune-related biological processes among LPS-upregulated genes. However, statistically significant functional enrichment was not observed among curcumin-associated DEGs or reversal candidates.

The findings provide a starting point for further investigation of curcumin-associated transcriptional regulation in microglial cells.

## 10. Repository Structure

```text
BV2-Curcumin-Transcriptomics/
├── README.md
├── data/
├── notebooks/
│   ├── 01_LPS_vs_Control.ipynb
│   ├── 02_Curcumin_LPS_vs_LPS.ipynb
│   └── 03_Comparative_Analysis.ipynb
├── figures/
└── results/
```

- **data/** — Input differential expression datasets and background gene list.
- **notebooks/** — Python analysis workflows and computational outputs.
- **figures/** — Volcano plots, comparative expression plots, and GO enrichment visualization.
- **results/** — Reversal candidate tables and GO enrichment results.

## 11. References and Resources

- [NCBI GEO — GSE23639](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE23639)
- [GEO2R](https://www.ncbi.nlm.nih.gov/geo/geo2r/)
- [ShinyGO](https://bioinformatics.sdstate.edu/go/)
- [Gene Ontology](https://geneontology.org/)
- [pandas Documentation](https://pandas.pydata.org/docs/)
- [Matplotlib Documentation](https://matplotlib.org/stable/)
