Name: Katarina Vucic \
Date: February 7, 2025 - \
Estimated Time: 6 hours \
Time Taken: 8.25 hours \
Amount of Time Taken: 15:15 - 15:45 (7), 16:45 - 17:15 (8), 12:30 - 14:15 (9), 16:30 - 19:30 (9), 23:00 - 00:00 (9), 10:15 - 12:45

---

## RMarkdown Tips:

Must include:
* Table of contents
* Code chunk specifications
* References using Bibtex

### Table of contents
```
---
title: "Title"
output: 
  html_document:
    toc: true
    toc_depth: 2
---
```

The `toc: true` creates a table of contents, and `toc_depth` specifies what levels of contents you should include (here it is # and ##).

### Code chunk specifications
* recommendations: `message=FALSE`

<img width="397" alt="Screenshot 2025-02-07 at 3 33 01 PM" src="https://github.com/user-attachments/assets/82d15263-05b9-4c7b-919b-db85c95c2d54" />

### References using bibtex

Step 1: add articles to a `references.bib`.
```
@article{cytoscape2003,
  title={Cytoscape: a software environment for integrated models of
biomolecular interaction networks},
  author={Shannon, Paul and Markiel, Andrew and Ozier, Owen and
Baliga, Nitin S and Wang, Jonathan T and Ramage, Daniel and Amin,
Nada and Schwikowski, Benno and Ideker, Trey},
  journal={Genome research},
  volume={13},
  number={11},
  pages={2498--2504},
  year={2003},
  publisher={Cold Spring Harbor Lab}
}
```

Step 2: add bibliography file to your RMarkdown file.
```
---
...
...
bibliography: references.bib
---
```

Step 3: add references using `@` {article tag} (ex. `@cytoscape2003`).
```
* [Cytoscape](www.cytoscape.org)[@cytoscape_2003] is a
freely available open-source, cross platform network
analysis software.
```

Step 4: set the citation style of your references (ex. is for biomed-central).
```
---
...
...
bibliography: references.bib
csl: biomed-central.csl
---
```


## Setting Up the RMarkdown Notebook

To setup the environment for this project, I used the following command:
```
docker run -e PASSWORD=bcb420 --rm \
  -v "$(pwd)":/home/rstudio/projects -p 8787:8787 \
  risserlin/bcb420-base-image:winter2025-arm64
```

### Downloading the Dataset

I have run into this error:
```
Error in read.table(file.path(download_dir, data_set_geoid, data_filename),  : 
  more columns than column names
```

 After running the following code:
```
# Package installations
library(GEOquery)

# Get the GEO description of your dataset
data_set_geoid <- "GSE264108"

# Get metadata for the file
gse <- getGEO(data_set_geoid, GSEMatrix = FALSE)
gse@header$summary

# Get names of supplementary files
# I will use the non-normalized one [0]
sfilenames <- getGEOSuppFiles(data_set_geoid, fetch_files = FALSE)
sfilenames$fname

data_filename <- sfilenames$fname[1]

download_dir <- file.path(getwd())
missing_files <- sfilenames$fname[!unlist(
  lapply(sfilenames$fname, FUN=function(x){
    file.exists(
      file.path(download_dir,data_set_geoid,x))}))]

if(length(missing_files) >0){
  for(i in 1:length(missing_files)){
    #get the supplementary files
    sfiles = getGEOSuppFiles(data_set_geoid,
                             filter_regex = missing_files[i],
                             baseDir = download_dir,
                             fetch_files = TRUE)
  }
}

proj_data <- read.table(
  file.path(download_dir,data_set_geoid,data_filename),
  header=TRUE,
  check.names=TRUE)
dim(proj_data)
```

⚠️ I am unsure of what the error could be, it seems that the data is not downloading properly though. I will come back to it in a bit since I spent a good 15 minutes trying to debug.

✅ There were issues with reading the table because the data is tab-separated. I noticed this by running `?read.table` and saw the seperator default is `sep=""`. Adding `sep="\t" fixed the issue and now the data imports fine!

### Dataset Cleaning and Sample Filtering

It was a little difficult to identify the sample types but I got the samples mapped as best as possible. Additionally I have decided to use data.frames to store my data, as I am more familiar with that syntax.

This dataset has 9000 genes assosciated with it.

`sample_dt`:
* "sample": sample accession number.
* "sampleCondition": the sample condition identifier.
* "cellType": where the cells are taken from, here it is blood.
* "diseaseState": whether the sample is from a healthy or tnbc patient.
* "treatmentProtocol": no treatment protocol for any samples.

The sample accession numbers are moved to the rows of the dataset. 

The dataset is filtered down to ~3000 genes after removing those not present in <7 samples. I will look into different filters to prevent removing so much data.

There is a good amount of separation between TNBC and Healthy patients. However, there is a lot of variance across samples which may cause issues with the downstream analysis. This data follows a similar mean-variance trend as the lecture dataset, which may cause issues with edgeR downstream.


## Identifier Mapping

Luckily the data is already mapped to human genes, so pulling out the identifiers was quite easy! All that is left to do with the identifiers is to determine how to deal with duplicate or empty entries.

### Duplicate Genes

There are 93 rows of duplicate genes, and 17 duplicate gene ids.
* Y_RNA         
* SNORA19
* DNAJC9-AS1
* SNORA74
* WDFY4
* LINC01481
* EMG1
* Metazoa_SRP
* U6
* SNORA11
* TMEM256-PLSCR3
* U3
* uc_338
* MATR3
* SNORA40
* PRICKLE4
* SNORA7

After cleaning, there is only 3 duplicates for one gene name `Y_RNA`. I am currently looking into how to deal with this.

## Discussion
Why is the dataset of interest to you?


What are the control and test conditions of the dataset?
* Control: Healthy Donor (HD) samples
* Condition: metastatic Triple Negative Breast Cancer (mTNBC) samples

How many samples in each of the conditions of your dataset?
* Each condition had 7 samples.

Were there expression values that were not unique for specific genes? How did you handle these?


Were there expression values that could not be mapped to current HUGO symbols?
* No, each gene was mapped to a HGNC symbol


Were there any outliers in your dataset? How were they handled in the originating paper? How many outliers were removed?


How did you handle replicates?
* First, I filtered out all genes present in less than 7 samples.
* I only have one gene remaining, `Y_RNA`, so I looked at the 


What is the final coverage of your dataset?