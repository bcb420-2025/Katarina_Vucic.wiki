Name: Katarina Vucic \
Date: March 3
Estimated Time: 15 hours\
Time Taken: 4.75 hours\
Amount of Time Taken: 10:15 - 11:00 (3), 17:30 - 19:00 (6), 13:00 - 15:30 (7), 13:00 - 14:00 (8), 21:00 - 22:00 (8), 12:30 - 14:00 (9), 15:00 - 16:30 (9)

---

This Journal entry is a part of the work done for Assignment 2.

Assignment 2 can be found here: [A2_KatarinaVucic.html]().

---

## Reference Notes

### Differential Expression

There are many different packages:
* Limma: *linear models of microarry*, the use of linear models to define differential expression, using empirical bayes to compute the odds of any gene being differentially expressed given its constants.
* edgeR: suite of methods specialized for Bulk RNAseq analysis, contains multiple methods to compute differntial expression including a similar general linear method to the limma package using the negative binomial model.
* DeSeq2: similar to edgeR just a different package.

MDS Plot: take a look at how the samples separate depending on different factors. 

Steps:
* Create a model and fit data to the model.
* Apply empirical Bayes to compute differential expression for the above described model.
* Check how many pass the thresholded p-value (x < 0.05) and how many pass correction.


### Heatmaps

A heatmap is a data graph that translates numbers into a colour scale over many samples and measurements.

Complex Heatmap is the recommendation and is very well documented.

Steps:
* Load in the data and map rownames to genes and colnames to samples.
* Select colour scale, typically [blue -> white -> red] for [low -> none (0) -> high] expression.
* May need to change scale if there are significant outliers in the data.
* Use row normalization to scale each row and centre them around the mean.
  * From each value we subtract the mean and divide by the standard deviation of the row.
  * Check if it is built in.
* To get a clearer picture, grab genes that only have genes with a p-value < 0.05.
* Annotate heatmap with sample, patient, tumour, source, etc. categories.


### Annotation Sources

There are a lot of sources that try and collate a lot of the smaller databases.

Want to know:
* Where does the source come from? (primary publications, curated by a consortium, computationally defined)
* How is it released and how often is it released?
* Is it versioned?

GMT File Format:
* File format defined by the GSEA tool, each row represents a pathway or gene set.
* Format is pathway name, pathway description, tab-delimited list of genes associated with this pathway.
* A lot of enrichment analysis tools can take this format as input.


## Notebook

### Setting Up the RMarkdown Notebook

To setup the environment for this project, I used the following command:

```
docker run -e PASSWORD=bcb420 --rm \
  -v "$(pwd)":/home/rstudio/projects -p 8787:8787 \
  risserlin/bcb420-base-image:winter2025-arm64
```

### Data Import

I had to go back to A1 and modify it to add a line to save the file as a CSV. I need to determine how the data should be handed in for this assignment. Currently, I see two possibilities:
1. We are allowed to upload the normalized dataset with our notebook (please please please).
2. Our notebooks should be run concurrently (A1 , A2) so the output should be produced in A1. If this is the case, then I will need to modify A1 and push it.

For now, I will assume 1 until I get a response on the discussion board.

### MDS Plots

I plotted by disease state, which shows good separation! However, the authors did not include a lot of data that I would like to use here. Specifically, they did not supply information on the tumour stage or the amount of chemotherapy the sample has received, all factors that they mention in their paper. I will continue searching for them, but since I scrounged the code and GEO Sample, Project, and SRA run to no-avail, I will continue on for now with only disease state.

### Differential Expression
I have run into another problem... only 572 genes pass differential expression with a p-value > 0.05, but only 2 of them pass FDR correction with 0.05. This is very concerning, will have to look into this later.

### Multiple Hypothesis Correction
After reading several papers and discussion forums, I have decided to go with a FDR cutoff of 0.1. This means that there are 13 genes of interest now. The general consensus in the scientific discovery community is that an FDR value < 0.1 is acceptable in the case of exploratory studies, where we are prioritizing discovery over stringent control of false positives (https://www.statsig.com/blog/understanding-significance-levels-a-key-to-accurate-data-analysis, https://groups.google.com/g/trinityrnaseq-users/c/T9VBfIAMbjU?pli=1). Other packages also make use of this cutoff, for example, the standard FDR cutoff in DeSeq2 is 0.1 (https://bioconductor.org/packages/release/bioc/manuals/DESeq2/man/DESeq2.pdf).

Sources:

## Task Tracker

| Day  | Time | Task | Status |
| ------------- | ------------- | ------------- | ------------- |
| March 3 | 10:15 - 11:00 | watched differential expression lecture | ✅ |
| March 6 | 17:30 - 18:15 | set up A2 document  | ✅ |
|  | 18:15 - 18:35 | watched heatmap lecture | ✅ |
|  | 18:35 - 18:50 | watched annotation sets lecture | ✅ |
| March 7 | 13:00 - 14:00 | generate MDS plots and decide on factors for model | ✅ |
|  | 14:00 - 15:30 | calculate differential expression (1) | ✅ |
| March 8 | 13:00 - 14:00 | perform multiple hypothesis testing (2) | ✅ |
|  |  | show DE genes using MA or Volcano plot (3) | ✅ |
| |  | identify genes of interest (3) | ✅ |
| March 9 | 12:30 - 13:30 | visualize with a heatmap (4) | ✅ |
|  | 15:00 - 16:30 | clean up differentially expressed code | ✅ |
|  | 16:30 -  | watched intro to ORA lecture | 📝 |
| March _ |  | watched intro to ORA lecture | |
| March _ |  | fix written content | |
| March _ |  | citations | |