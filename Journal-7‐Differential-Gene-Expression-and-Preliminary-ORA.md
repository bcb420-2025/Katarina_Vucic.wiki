Name: Katarina Vucic \
Date: March 3
Estimated Time: 15 hours\
Time Taken: 0.75 hours\
Amount of Time Taken: 10:15 - 11:00 (3), 17:30 - 18:30 (6)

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
| March 3 | 10:15 - 11:00 | watched lectures relevant to the assignment | ✅ 
| March 6 | 17:30 - 18:00 | set up A2 document  | ✅ 
| March 6 | 18:00 - 19:30 | finished lectures relevant to the assignemnt  | 📝 
