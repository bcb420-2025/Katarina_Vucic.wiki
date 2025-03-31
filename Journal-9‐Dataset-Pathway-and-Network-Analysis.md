---

Name: Katarina Vucic \
Date: March 24, 2025 - March _, 2025
Estimated Time: 20 hours\
Time Taken: 9.5 hours \
Amount of Time Taken: 17:00 - 19:00 (24), 19:30 - 20:30 (25), 19:00 - 20:00 (27), 16:00 - 18:00 (28), 13:00 - 14:00 (30), 17:00 - 20:30 (30)

---

This Journal entry is a part of the work done for Assignment 3.

Assignment 3 can be found here: [A3_KatarinaVucic.html](https://github.com/bcb420-2025/Katarina_Vucic/blob/main/A3_KatarinaVucic.html).

---

## Reference Notes

### GSEA

Explore -> Clean -> Normalize -> Score.

ORA:
* extract gene list from omics experiment
  * thresholded: usimg a threshold 
     * G:Profiler
  * non-thresholded: full ranked list (walks up or down list)
     * GSEA
* perform pathway enrichment analysis
* visualize
* interpret

GSEA Analysis:
* calculates ranked list using T-test
* walks down list and every gene for a set that it encounters increases the score
* calculates for each gene set
* calculates p-value from shuffling gene sets and recalculates, then compares with what you got

GSEA program:
* a standalone Java program
* scriptable by calling JAR
* a lot of functionality but clunky to use through the interface Java
* contains a bunch of gene set data (updated once a year)

Do we need to download Bader lab genesets for GSEA for A3?

### Cytoscape

Six Degrees of Separation:
* everyone in the world is connected by at most six links
* connection to networks of genes
  * networks are everywhere:
    * molecular netowkrs
    * cell-cell communications
    * nervous systems
    * social networks

Networks for Biology:
* reduce complexity, more efficient than tables, great for data integration, intuitive visualization
* represent relationships of biological molecules
* useful for discovering relationships in large data sets
* visualize multiple data types together
* network analysis:
  * finding sub-networks within certain properties
  * finding paths between nodes or other network motifs
  * finding central nodes in network topology (hub genes)
* applications:
  * detection of protein complexes/other modular structures
  * gene function prediction
  * subnetwork based diagnoses
  * motif analysis
  * network alignment and comparison
  * pathway based gene-association

Network Basics:
* node and edge (interaction/pathway)
* node degree: measure of similarity between nodes
* cluster: group of genes
* analysis: topological properties, hubs and subnetworks, classify, cluster, diffuse, over-representation
* visualization: data overlays, layouts, exploratory analysis, context and interpretation

Mising in Networks:
* dynamics like wave or loops
* details like atomic structures
* context like cell type

Cytoscape:
* open source software platform for visualization and analyzing complex networks
* manipulate networks, filter/query, automatic layout, network import

<img width="853" alt="Screenshot 2025-03-24 at 6 55 32 PM" src="https://github.com/user-attachments/assets/bb749e27-e0d2-4547-8f69-5661b8f1c655" />

Use EnrichmentMap Cytoscape App 3.3 for A3.

Rewatch lecture for guide to what does what in Cytoscape.

## Notebook

### Setting Up the RMarkdown Notebook

To setup the environment for this project, I used the following command:

```
docker run -e PASSWORD=bcb420 --rm \
  -v "$(pwd)":/home/rstudio/projects -p 8787:8787 \
  risserlin/bcb420-base-image:winter2025-arm64
```

### Running GSEA

So I decided to be ambitious and do GSEA in R, unfortunately I have been struggling with this for days now. I tried fgsea from lecture, but ran into an issue installing it from Bioconductor because my C++ version is too low. Then I tried GVSA (also mentioned in lecture), but then found out it only works for single-samples. 

Now, I want to try the version from the [tutorial](https://risserlin.github.io/CBW_pathways_workshop_R_notebooks/run-gsea-from-within-r.html) attached in Quercus, but our assignment is supposed to run in the bcb420 docker which does not contain this jar file so now I am even more confused.

Update: the BCB420 docker has GSEA installed and i never realized! 

Update again: I got it working!!

### Analyzing GSEA Results

I found this section on the GSEA website for [Interpreting GSEA Results](https://www.gsea-msigdb.org/gsea/doc/GSEAUserGuideFrame.html?_Interpreting_GSEA_Results), so I will use this to help me out.

I am trying to embed the index.html file generated, but the output directory name keeps changing even though i specified it. I will just embed the first one I ran for now and figure this out later.

### Cytoscape

I am having a lot of issues with Cytoscape, specifically with installing the AutoAnnotate package that is severely outdated and will not download on any Mac with security handling... once security handling is bypassed the actual jar file won't even load. Not sure how I am going to work this one out but will have to look into workarounds or other annotation methods.

## Task Tracker

| Day  | Time | Task | Status |
| ------------- | ------------- | ------------- | ------------- |
| March 24 | 17:00 - 17:15 | project and journal setup | ✅ |
| | 17:15 - 18:15 | make GSEA lecture notes | ✅ |
| | 18:15 - 19:00 | make cytoscape lecture notes | ✅ |
| March 25 | 19:30 - 20:30 | add A1 and A2 background and report structure | ✅ |
| March 27 | 19:00 - 20:00 | make enrichment maps lecture notes | ✅ |
| March 30 | 17:00 - 18:30 | conduct non-threshold gene set enrichment analysis (1) | ✅ |
| | 18:30 - 19:30 | make cytoscape automation lecture notes | ✅  |
| | 19:30 - 20:30 | create an enrichment map (1) | 📝  |
| March _ | __:__ - __:__ | summarize enrichment results (2) |  |
| March _ | __:__ - __:__ | compare enrichment results to A2 (3) |  |
| March _ | __:__ - __:__ | create an enrichment map (1) |  |
| March _ | __:__ - __:__ | annotate your network (2) |  |
| March _ | __:__ - __:__ | make a publication ready figure (3) |  |
| March _ | __:__ - __:__ | collpase your network to a theme network (4) |  |
| March _ | __:__ - __:__ | interpret with original paper and A2 results (1) |  |
| March _ | __:__ - __:__ | look for evidence in publications (2) |  |
| March _ | __:__ - __:__ | add additional interpretation (1/2/3) |  |
| March _ | __:__ - __:__ | general formatting cleanup |  |
| March _ | __:__ - __:__ | fix written content |  |
| March _ | __:__ - __:__ | draw conclusions from paper |  |
| March _ | __:__ - __:__ | fix tables from feedback |  |
| March _ | __:__ - __:__ | citations and bibliography |  |
| March _ | __:__ - __:__ | fix figure titles and captions |  |
| March _ | __:__ - __:__ | improve overall design from feedback |  |
| March _ | __:__ - __:__ | quercus submission, run docker, add link to github wiki |  |

## References

See [A3_references.bib](https://github.com/bcb420-2025/Katarina_Vucic/blob/main/A3_references.bib) for a full list of references.