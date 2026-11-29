# Transcriptomic Analysis of Curcumin-Associated Reversal of LPS-Induced Gene Expression in BV-2 Microglia

## 1. Project Overview

This project explores the transcriptional changes associated with curcumin treatment in lipopolysaccharide (LPS)-stimulated BV-2 microglial cells using publicly available microarray data.

The primary objectives are to:

- Identify differentially expressed genes (DEGs) following LPS stimulation.
- Investigate gene expression changes associated with curcumin co-treatment.
- Identify candidate genes showing opposite expression changes between the two comparisons.
- Explore the biological relevance of these candidate genes through Gene Ontology (GO) enrichment analysis.

## 2. Dataset

- **Accession:** GSE23639
- **Source:** NCBI Gene Expression Omnibus (GEO)
- **Organism:** Mus musculus
- **Cell type:** BV-2 microglial cells
- **Data type:** Microarray
- **Experimental groups:** Control, LPS, Curcumin, LPS + Curcumin
- **Sample size:** 3 samples per group

Two comparisons were selected for this project:

1. LPS vs. Control
2. LPS + Curcumin vs. LPS

Dataset: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE23639

## 3. Tools and Technologies

- GEO2R — Differential expression analysis
- Python — Data processing and comparative analysis
- pandas — Data manipulation
- NumPy — Numerical calculations
- Matplotlib — Data visualization
- Google Colab — Computational environment
- ShinyGO — GO enrichment analysis

## 4. Analysis Workflow

1. Public transcriptomic data collection
2. Differential expression analysis using GEO2R
3. Data preprocessing and DEG filtering
4. Volcano plot visualization
5. Probe-level integration of two comparisons
6. Identification of expression reversal candidates
7. Comparative visualization of gene expression changes
8. GO enrichment and biological interpretation

## 5. Methods

DEGs were selected using the following thresholds:

- Adjusted p-value < 0.05
- Absolute log2 fold change ≥ 1

Probes without gene symbols were excluded from gene-level summaries. For genes represented by multiple significant probes, a representative probe was selected primarily based on the lowest adjusted p-value.

The two differential expression datasets were merged using probe IDs. Reversal candidates were defined as probes meeting the DEG criteria in both comparisons and exhibiting opposite directions of expression change.

GO Biological Process enrichment analysis was performed using ShinyGO, with an FDR threshold of 0.05.

## 6. Results

### 6.1 Differential Expression Analysis

| Comparison | DEG probes | Unique gene symbols | Upregulated | Downregulated |
|---|---:|---:|---:|---:|
| LPS vs. Control | 2,136 | 1,312 | 633 | 679 |
| LPS + Curcumin vs. LPS | 20 | 18 | 5 | 13 |

LPS stimulation was associated with increased expression of inflammatory response-related genes, including Il6, Csf3, and Ptgs2.

### 6.2 Identification of Reversal Candidates

Among 45,018 matched probes, 12 probes met the DEG criteria in both comparisons and exhibited opposite expression changes.

After removing duplicate gene symbols, 11 candidate genes were identified:

Tcstv3, Ms4a4d, Fam3b, Tmem26, Macc1, Ms4a4c, Spats2l, Hck, Vnn3, Isg20, and Edn1.

All 11 candidates showed increased expression following LPS stimulation and decreased expression following curcumin co-treatment.

### 6.3 GO Enrichment Analysis

Significant enrichment of immune-related biological processes was observed among the 633 LPS-upregulated genes, including:

- Innate immune response
- Response to bacterium
- Response to cytokine
- Defense response

No GO terms met the FDR threshold of 0.05 in the curcumin-associated DEG set or the reversal candidate set.

These negative enrichment results were retained to ensure transparent reporting.

## 7. Biological Interpretation

The identified reversal candidates provide potential targets for further investigation of curcumin-associated transcriptional regulation.

Hck, Isg20, Edn1, and Vnn3 were prioritized for exploratory biological interpretation because of their potential relevance to immune signaling, inflammatory responses, or oxidative stress-related processes.

These observations are hypothesis-generating and do not establish direct molecular targets or causal mechanisms of curcumin.

## 8. Limitations

- Limited sample size of three samples per experimental group.
- Simplified representative probe selection.
- Potential statistical dependence between contrasts sharing the LPS group.
- No direct comparison between the LPS + Curcumin group and the untreated control group.
- Curcumin-only treatment was not analyzed.
- No independent experimental validation.
- No statistically significant GO enrichment among curcumin-associated DEGs or reversal candidates.
- Consistency of preprocessing between the exported GEO2R results and the effective GO background and gene mapping require further verification.

## 9. Conclusion

This exploratory transcriptomic analysis identified 11 candidate genes exhibiting opposite expression changes following LPS stimulation and curcumin co-treatment.

The findings provide a starting point for investigating curcumin-associated regulation of inflammatory gene expression in microglial cells.

Further statistical and experimental validation is required to establish biological mechanisms and confirm restoration toward untreated expression levels.

## 10. References and Resources

- NCBI GEO: GSE23639
- GEO2R: https://www.ncbi.nlm.nih.gov/geo/geo2r/
- ShinyGO: https://bioinformatics.sdstate.edu/go/
- Gene Ontology: https://geneontology.org/