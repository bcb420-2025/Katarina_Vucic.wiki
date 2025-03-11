Name: Katarina Vucic \
Date: March 11, 2025 \
Estimated Time: 1 hours\
Time Taken: 0.75 hours\
Amount of Time Taken: 00:00 - 00:45

---

## g:profiler

Using the list of genes found [here](https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt) as our query set, we will use [g:profiler](https://biit.cs.ut.ee/gprofiler/gost) to perform enrichment analysis with the Reactome, GO: Biologoical Process, and Wiki Pathways datasets using Benjamini Hochberg FDR correction (Kolberg et al., 2023).

### 1. What is the top term returned in each data source?

The top term in GO: Biological Process is `immune response` (GO:0006955), Reactome is `Immune System` (REAC:R-HSA-168256), and Wiki Pathways is `TYROBP causal network in microglia`(WP:WP3945).

### 2. How many genes are in each of the above genesets returned? 

The GO: Biological Process `immune response` group has 2008 genes, the Reactome `Immune System` group has 2079 genes, and the Wiki Pathways `TYROBP causal network in microglia` has 60 genes.

### 3. How many genes from our query are found in the above genesets?

The number of genes in our set that were found in GO: Biological Process `immune response` group was 256 genes, the Reactome `Immune System` group was 218 genes, and the Wiki Pathways `TYROBP causal network in microglia` group was 27 genes.

### 4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?

When we limit between 2-200 genes, we lose a lot of the general gene groups and are left with more specific functions. Now, the top term in GO: Biological Process is `antigen processing and presentation` (GO:0019882), and Reactome is `Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell` (REAC:R-HSA-198933). The top term for Wiki Pathways is still `TYROBP causal network in microglia` (WP:WP3945), since it is a smaller group. The new gene overlaps are 42 genes in our set out of 116 in the GO: Biological Process `antigen processing and presentation` group, and 46 genes in our set out of 181 in the Reactome `Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell` group.

### 5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?

The 4 ovarian cancer expression subtypes are:
* Mesenchymal: Excessive myofibroblast infiltration, epithelial–mesenchymal gene expression signature, desmoplasia poor survival, and primary treatment failure (Leong et al., 2015, Chen et al., 2018).
* Immunoreactive: Infiltration of immune cells, high intratumoural T-cell infiltration, chemokine expression, generally favorable prognosis (Leong et al., 2015, Chen et al., 2018).
* Differentiated: Intermediate outcome, shares gene expression features with serous borderline tumours (Leong et al., 2015).
* Proliferative: Low differentiation marker expression, limited inflammation, poor prognosis, activation of oncogenic and stem cell pathways (MYCN, LIN28B, HMGA2), and Let-7 microRNA repression (Leong et al., 2015).

I believe this list represents the immunoreactive subtype, due to many of the higher terms involving T-cells, antigen, leukocyte, and chemokine proliferation and regulation. The top 5 GO: Biological Process terms are antigen processing and presentation, alpha-beta T cell activation, positive regulation of leukocyte proliferation, regulation of T cell proliferation, and leukocyte mediated cytotoxicity, which all fall under the immunoreactive subtype. Two in the top 5 Reactome hits are Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell and Antigen processing-Cross presentation, and T cell modulation in pancreatic cancer and T cell activation SARS CoV 2 are at numbers 7 and 8 in the Wiki Pathways.

### 6. Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with in g:profiler?

TFEC is not found annotated in any of the significant pathways returned by g:profiler. However, by searching Ensembl I found that it is assosciated with some Reactome pathways, namely the `Transcriptional and post-translational regulation of MITF-M expression and activity` pathway (R-HSA-9856649), `Developmental Biology` (R-HSA-1266738), and `MITF-M-regulated melanocyte development` pathway (R-HSA-9730414).

## References
Chen, G. M., Kannan, L., Geistlinger, L., Kofia, V., Safikhani, Z., Gendoo, D. M. A., Parmigiani, G., Birrer, M., Haibe-Kains, B., & Waldron, L. (2018). Consensus on Molecular Subtypes of High-Grade Serous Ovarian Carcinoma. Clinical Cancer Research, 24(20), 5037–5047. https://doi.org/10.1158/1078-0432.ccr-18-0784Kolberg, L., Raudvere, U., Kuzmin, I., Adler, P., Vilo, J., & Peterson, H. (2023). g:Profiler-interoperable web service for functional enrichment analysis and gene identifier mapping (2023 update). Nucleic Acids Research, 51(W1), gkad347. https://doi.org/10.1093/nar/gkad347Leong, H. S., Galletta, L., Etemadmoghadam, D., George, J., Köbel, M., Ramus, S. J., & Bowtell, D. (2015). Efficient molecular subtype classification of high-grade serous ovarian cancer. The Journal of Pathology, 236(3), 272–277. https://doi.org/10.1002/path.4536