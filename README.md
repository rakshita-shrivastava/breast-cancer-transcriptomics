# Breast Cancer Transcriptomics and Differential Gene Expression Analysis

## Project Overview
An independent bioinformatics project investigating gene expression differences between breast cancer and normal breast tissue using publicly available microarray data from the NCBI Gene Expression Omnibus (GEO).

**Dataset:** GSE42568  
**Organism:** Homo sapiens  
**Research Area:** Molecular Oncology | Cancer Genomics | Computational Biology

## Objectives
- Identify differentially expressed genes (DEGs) between cancer and normal tissue.
- Identify significantly upregulated and downregulated genes.
- Visualise gene expression differences using volcano plots.
- Perform Gene Ontology and pathway enrichment analysis.
- Investigate potential cancer-associated biomarkers and their biological significance.

## Methodology
1. Retrieved breast cancer gene expression data from NCBI GEO.
2. Performed differential expression analysis using GEO2R and the limma statistical framework.
3. Applied adjusted p-value and log2 fold-change criteria to identify significant genes.
4. Generated volcano plots and gene expression visualisations using Python.
5. Performed functional enrichment analysis using g:Profiler.
6. Investigated enriched biological processes, molecular functions and cellular components.
7. Interpreted candidate genes in the context of breast cancer biology.

## Tools and Technologies
- NCBI GEO / GEO2R
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- g:Profiler
- Gene Ontology (GO)

## Key Findings
The analysis identified extensive differential gene expression between the two tissue groups. Candidate genes included FHL1, ACSM5, PDE3B, LYVE1, CIDEA, GPD1 and FOXP2 in the negatively expressed gene list.

Functional enrichment analysis highlighted biological processes involving lipid metabolism, cell differentiation, DNA replication, chromosome segregation and cellular organisation across the submitted gene lists.

These findings provide candidate molecular associations for further investigation and validation.

**Differential Gene Expression**

A total of 16,798 significant probe-level results were identified in the exported differential expression table using an adjusted p-value threshold of less than 0.05.

Using an additional log2 fold-change threshold of ±1, the analysis identified:

3,389 upregulated probe-level results.
3,085 downregulated probe-level results.

The analysis identified several candidate genes for further investigation, including FHL1, ACSM5, PDE3B, LYVE1, GLYAT, CIDEA, FOXP2, ACADL and GPD1.

These genes were selected based on their differential expression statistics and require further biological investigation.

**Functional Enrichment Analysis**

Functional enrichment analysis was performed using g:Profiler and Gene Ontology annotations.
The enrichment results included biological processes associated with:
Fat cell differentiation.
Generation of precursor metabolites and energy.
Cell-substrate adhesion.
Nuclear chromosome segregation.
DNA strand elongation involved in DNA replication.
Epithelial structure maintenance.

Additional molecular function and cellular component annotations included protein binding, DNA binding, lipid droplets, extracellular matrix and cytoplasm.

These findings indicate that the submitted gene set is associated with multiple biological functions involving cellular organisation, metabolism, differentiation and chromosome-related processes.

Since the enrichment analysis used a combined gene list, these annotations cannot be assigned specifically to upregulated or downregulated genes.

## Limitations
- Bulk microarray analysis measures average expression across mixed cell populations.
- Microarrays are limited to predefined probes and may not detect novel transcripts.
- Differences in cellular composition can influence observed expression patterns.
- Differential expression and enrichment do not establish causality.
- Candidate biomarkers require independent validation using methods such as qPCR, RNA-seq or immunohistochemistry.

## Repository Contents
- `notebooks/`: Python analysis notebook.
- `data/`: Differential expression results and gene tables.
- `figures/`: Visualisations and enrichment results.
- `report/`: Detailed research report.

## Data Source
NCBI Gene Expression Omnibus: [GSE42568](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE42568)

## Project Status
Independent computational research project.
