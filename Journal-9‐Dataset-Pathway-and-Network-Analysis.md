---

Name: Katarina Vucic \
Date: March 24, 2025 - March _, 2025
Estimated Time: 20 hours\
Time Taken: 19.5 hours \
Amount of Time Taken: 17:00 - 19:00 (24), 19:30 - 20:30 (25), 19:00 - 20:00 (27), 16:00 - 18:00 (28), 13:00 - 14:00 (30), 17:00 - 20:30 (30), 14:30 - 16:30 (31), 17:30 - 19:30 (31), 21:30 - 00:30 (31), 13:00 - 14:30 (1)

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

Missing in Networks:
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

Update: I managed to manually install AutoAnnotate and the other enrichment packaged.

I set up a network with these parameters.

<img width="1440" alt="Screenshot 2025-03-30 at 7 17 40 PM" src="https://github.com/user-attachments/assets/a8863ec1-87b4-443d-b1d7-a1088086a056" />

Network Analyzer Results:
* Number of nodes: 114  
* Number of edges: 1205  
* Avg. number of neighbors:   40.561  
* Network diameter:   4  
* Network radius:   2  
* Characteristic path length:    1.314  
* Clustering coefficient:    0.975  
* Network density:    0.724  
* Network heterogeneity:    0.368  
* Network centralization:    0.156  
* Connected components:  30  
* Analysis time (sec):    0.076  

Next, I used the Filter panel to filter for nodes with NES score > 0, and hide these results.

<img width="473" alt="Screenshot 2025-03-31 at 2 04 36 PM" src="https://github.com/user-attachments/assets/4ecab82d-052b-4ef3-8aad-58c824d62f84" />

When removing nodes with NES score > 0, we have:
* Number of nodes:  58  
* Number of edges: 1156  
* Avg. number of neighbors:   40.561  
* Network diameter:   4  
* Network radius:   2  
* Characteristic path length:    1.314  
* Clustering coefficient:    0.975  
* Network density:    0.724  
* Network heterogeneity:    0.368  
* Network centralization:    0.156  
* Connected components:   2  
* Analysis time (sec):    0.008  

Next, applyLayout > Settings... > Default Spring Length to 150 for Biogenesis and Mitochondrial Translation termination groups and 350 for SRP Protein Decay Synthesis Group.

Now, go into Style and make the following changes:
* Label Position: 
  * Node Anchor Points: South
  * Label Anchor Points: North
* Label Transparency: 200
* Label Font Size: 36
* Label Background Shape: Rectangle
* Label Background Color: Pink

Manually adjust the nodes so that no text overlaps. 

YAY enrichment map complete!

![TNBC_vs_Healthy GseaPreranked](https://github.com/user-attachments/assets/b69762b2-643f-407d-8318-4289f7d370c1)

And thematic map also complete!

![TNBC_vs_Healthy_Summary_Network](https://github.com/user-attachments/assets/e820def6-1036-4c8e-ab2d-16a3b731be3f)

Cytoscape was very hard to use and crashed several times when I was running it, including in the video recording I took for a tutorial on how I designed my graph. This application is very frustrating to use, and highlights the need for an easy Enrichment Map package in R. This was very upsetting because several times my work was lost, resulting in wayyyyy too much time being spent on making a simple graph. Here is the [video](https://drive.google.com/file/d/1I99DGEaaILFUarOYFKvtK1q-scXbUTrK/view?usp=sharing) I took for my final run, after several experiments, and it crashed from 6:10 - 8:10.

Update: I just realized that I was looking at not enriched genes instead of enriched genes. I will have to start entirely over now.

#### Full Enrichment Map

I am now taking inspiration from [exercise 3](https://baderlab.github.io/CBW_Pathways_2024/gsea_mod3.html#exercise-3---autoannotate-the-network) to make the full network. The manual tweaking is very tedious, and this is taking me quite a while to complete.

Update: my Cytoscape fully crashed and all of this work is gone. I am really unsure of what to do right now, because Cytoscape has been consuming so much of my time. The video is [here](https://drive.google.com/file/d/1JHdICNFH7UYucJbIXZIHT54buT_dbxei/view?usp=drive_link).

## Update

I got an extension on this assignment until April 4th 8pm due to these Cytoscape issues, however, due to unforseen issues with my thesis project, I will need to take the 2.5% extension penalty per day to submit the assignment later.

## Task Tracker

| Day  | Time | Task | Status |
| ------------- | ------------- | ------------- | ------------- |
| March 24 | 17:00 - 17:15 | project and journal setup | ✅ |
| | 17:15 - 18:15 | make GSEA lecture notes | ✅ |
| | 18:15 - 19:00 | make cytoscape lecture notes | ✅ |
| March 25 | 19:30 - 20:30 | add A1 and A2 background and report structure | ✅ |
| March 27 | 19:00 - 20:00 | make enrichment maps lecture notes | ✅ |
| March 28 | 16:00 - 18:00 | conduct non-threshold gene set enrichment analysis (1) | |
| March 30 | 17:00 - 18:30 | conduct non-threshold gene set enrichment analysis (1) | ✅ |
| | 18:30 - 19:30 | make cytoscape automation lecture notes | ✅  |
| | 19:30 - 20:30 | create an enrichment map (1) | |
| March 31 | 13:30 - 14:30 | create an enrichment map (1) | ✅ |
| | 14:30 - 16:30 | annotate your network (2) | ✅  |
| | 17:30 - 19:30 | make a publication ready figure (3) | ✅  |
| | 19:30 - 20:00 | collpase your network to a theme network (4) | ✅  |
| | 21:30 - 00:30 | write up enrichment section | ✅  |
| April 1 | 13:00 - 14:30 | create an enrichment map (1) | 📝  |
| |  | summarize enrichment results (2) |  |
| March _ | __:__ - __:__ | compare enrichment results to A2 (3) |  |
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