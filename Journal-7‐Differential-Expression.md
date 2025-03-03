Name: Katarina Vucic \
Date: March 3
Estimated Time: 3 hours\
Time Taken: 0.75 hours\
Amount of Time Taken: 10:15 - 11:00

---

## Differential Expression

There are many different packages:
* Limma: *linear models of microarry*, the use of linear models to define differential expression, using empirical bayes to compute the odds of any gene being differentially expressed given its constants.
* edgeR: suite of methods specialized for Bulk RNAseq analysis, contains multiple methods to compute differntial expression including a similar general linear method to the limma package using the negative binomial model.
* DeSeq2: similar to edgeR just a different package.

MDS Plot: take a look at how the samples separate depending on different factors. 

Steps:
* Create a model and fit data to the model.
* Apply empirical Bayes to compute differential expression for the above described model.
* Check how many pass the thresholded p-value (x < 0.05) and how many pass correction.




