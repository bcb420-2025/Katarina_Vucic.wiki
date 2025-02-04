Name: Katarina Vucic \
Date: January 22, 2025 - February 4, 2025 \
Estimated Time: 2 hours \
Time Taken: 3 hours \
Amount of Time Taken: 16:00 - 16:30 (22), 20:30 - 21:30 (26), 12:30 - 14:00 (27), 9:45 - 10:15 (4)

Note: I changed the title of this journal entry to better fit the assignment, and now all of the page history is gone. This notebook was started on January 22 and worked on at the times specified in the "amount of time taken" section above. For further proof, if you compare the revisions in commits
[e0d6484](https://github.com/bcb420-2025/Katarina_Vucic/wiki/Home/e0d6484f199dddb7b09f1bbc213b56bdfbba38f3) and [f7e0a1d](https://github.com/bcb420-2025/Katarina_Vucic/wiki/Home/f7e0a1d2771aee47b147b60b583dbda503a1e32d), the times and revision align with this change.

----

## Selecting an Expression Data Set

The goal is to find a dataset...
* with good coverage;
* not much older than ten years (quality!);
* with sufficient numbers of replicates;
* collected under interesting conditions;
* Contains at least 2 classes, or conditions to enable differential expression calculation mapped to unique human gene identifiers.

Need to find an RNASeq (recommended Bulk RNASeq) database on [GEO](https://www.ncbi.nlm.nih.gov/gds). None of my research deals with RNASeq or any disease in specific, so it will be a little challenging for me to find a dataset that applies to my research. Instead, I will use this opportunity to learn about other pathways and choose a topic I am interested in learning about!

### Interests
* cancer: 
  * breast: i know these pathways the best out of all the cancers, and there is a lot of research into them. could do something like p53, BRCA2, MAPK.
  * liver
* dementia
  * personal interest, there are some datasets on GO but I have not looked at them in detail.

### Dataset Deep Dives

#### Dataset 1

Paper: [Alteration of DNMT1/DNMT3A by eribulin elicits global DNA methylation changes with potential therapeutic implications for triple-negative breast cancer](https://www.biorxiv.org/content/10.1101/2023.06.09.544426v1). \
Dataset: [GSE234881](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE234881). 

❌ Rejected because it is not bulk RNA seq.


#### Datatset 2


Paper: [Inosine monophosphate dehydrogenase 2 (IMPDH2) modulates response to therapy and chemo-resistance in triple negative breast cancer](https://www.nature.com/articles/s41598-024-85094-5). \
Dataset: [GSE264197](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE264197).

❌ Reject because the authors did not generate the bulk RNAseq data themselves, and instead performed statistcial analysis on already created datasets, which is the point of this assignment.


#### Dataset 3

Paper: N/A.\
Dataset: [GSE281158](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE281158).

❌ Rejected because there is no paper associated since it is a recent dataset.


#### Dataset 4

Paper: [Therapeutic benefits of maintaining CDK4/6 inhibitors and incorporating CDK2 inhibitors beyond progression in breast cancer](https://pubmed.ncbi.nlm.nih.gov/39605351/).\
Dataset: [GSE279160](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE279160).

❌ Rejected... the experiment looks super interesting but I worry that it is too specific for me to derive any unique conclusions.


#### Dataset 5

Paper: [Triple-negative breast cancer modifies the systemic immune landscape and alters neutrophil functionality](https://pubmed.ncbi.nlm.nih.gov/39843922/)
Journal: [GSE264108](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE264108)

📝 Pending... this dataset looks very interesting, has Ensembl symbols which would be easy to map, has more samples, is more broad than the other analysis, and I believe I would be able to draw more unique conclusions from it since these authors had a pretty narrow scope and this dataset was only a small part in their experiment.
