---

Name: Katarina Vucic \
Date: March 24, 2025 - March _, 2025
Estimated Time: 20 hours\
Time Taken: 2 hours \
Amount of Time Taken: 17:00 - 19:00 (24), 19:30 - 20:30 (25)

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


## Task Tracker

| Day  | Time | Task | Status |
| ------------- | ------------- | ------------- | ------------- |
| March 24 | 17:00 - 17:15 | project and journal setup | ✅ |
| | 17:15 - 18:15 | make GSEA lecture notes | ✅ |
| | 18:15 - 19:00 | make cytoscape lecture notes | ✅ |
| March 25 | 19:30 - 20:30 | add A1 and A2 background and report structure | ✅ |
| March _ | __:__ - __:__ | conduct non-threshold gene set enrichment analysis (1) |  |
| March _ | __:__ - __:__ | summarize enrichment results (2) |  |
| March _ | __:__ - __:__ | compare enrichment results to A2 (3) |  |
| March _ | __:__ - __:__ | make enrichment maps lecture notes |  |
| March _ | __:__ - __:__ | make cytoscape automation lecture notes |  |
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