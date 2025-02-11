Name: Katarina Vucic \
Date: February 7, 2025 - February 11, 2025 \
Estimated Time: 6 hours \
Time Taken: 22.25 hours \
Amount of Time Taken: 15:15 - 15:45 (7), 16:45 - 17:15 (8), 12:30 - 14:15 (9), 16:30 - 19:30 (9), 23:00 - 00:00 (9), 10:15 - 12:45 (10), 16:00 - 17:30 (10), 18:45 - 19:45 (10), 22:30 - 01:30 (11), 02:30 - 06:00 (11), 12:00 - 15:00 (11), 15:30 - 17:30 (11)

---

This Journal entry is a part of the work done for Assignment 1, and is a continuation of [Journal 4-Dataset Selection](https://github.com/bcb420-2025/Katarina_Vucic/wiki/Journal-4%E2%80%90Dataset-Selection). 

Assignment 1 can be found here: [A1_KatarinaVucic.html](https://github.com/bcb420-2025/Katarina_Vucic/blob/main/A1_KatarinaVucic.html).

---

## RMarkdown Tips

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

This dataset has ~9000 genes assosciated with it.

`sample_df`:
* "sample": sample accession number.
* "sampleCondition": the sample condition identifier.
* "cellType": where the cells are taken from, here it is blood.
* "diseaseState": whether the sample is from a healthy or tnbc patient.
* "treatmentProtocol": no treatment protocol for any samples.

The sample accession numbers are moved to the rows of the dataset. 

To remove low read counts I looked at how many of each sample is in the dataset. 
```
sample_dt <- data.table::data.table(sample_df)
sample_dt[, (count = .N), by = sample_dt$diseaseState]
```

Since there are 7 samples in each case I decided to remove any genes present in less than 7 samples.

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

At first, I wanted to see if there were any similarities between these duplicates. I used gprofiler but could not find anything significant so I took out the code.
```
library(gprofiler2)
gostres <- gost(query = dup_genes$ensembl_gene_id, organism = "hsapiens")

head(gostres$result)
```

After removing low counts, there is only 3 duplicates for one gene name `Y_RNA`. I am currently looking into how to deal with this.

I struggled a lot with figuring out how to deal with duplicate genes. Ultimately, I decided to average the duplicates after examining their distribution across samples using a line plot.

```
# identify duplicate gene identifiers in the tnbc_data
dup_genes <- tnbc_data[duplicated(tnbc_data$external_gene_id),]

# retrieve duplicate ids in filtered_tnbc_data
filtered_dup_genes <- rownames(filtered_tnbc_data)[rownames(filtered_tnbc_data) %in% dup_genes$ensembl_gene_id]
print(tnbc_data[filtered_dup_genes, c("ensembl_gene_id", "external_gene_id")])

# retrieve counts for duplicated data
filtered_dup_tnbc_data <- data.frame(filtered_tnbc_data[rownames(filtered_tnbc_data) %in% c("ENSG00000207034", "ENSG00000202019", "ENSG00000222852"), ])

plot_filtered_dup_tnbc_data <- filtered_dup_tnbc_data
plot_filtered_dup_tnbc_data$gene <- rownames(filtered_dup_tnbc_data)

# reshape the data from wide to long format
plot_filtered_dup_tnbc_data <- plot_filtered_dup_tnbc_data %>%
  pivot_longer(cols = -gene, names_to = "sample", values_to = "expression")

# plot the expression data per sample for Y_RNA
ggplot(plot_filtered_dup_tnbc_data, aes(x = sample, y = expression, color = gene, group = gene)) +
  # draw line 
  geom_line(size = 1) + 
  # draw points
  geom_point(size = 2) + 
  theme_minimal() +
  labs(title = "Y_RNA Gene Counts Across Samples",
       x = "Sample",
       y = "Counts") +
  # angle text so sample is readable
  theme(axis.text.x = element_text(angle = 45, hjust = 1))

# average the sample counts for the duplicated genes.
filtered_tnbc_data["ENSG00000207034", ] <- colMeans(filtered_dup_tnbc_data, na.rm = TRUE)

# remove duplicate rows
filtered_tnbc_data <- filtered_tnbc_data[!(rownames(filtered_tnbc_data) %in% c("ENSG00000202019", "ENSG00000222852")), ]

```

❌ I found that there was also 2 for `Metazoa_SRP`. Originally I did not realize that duplicated() takes the duplicate entries and not the first entry.

## Outliers

I decided to compare the interquartile ranges of the un-normalized and normalized data. I also looked into the percentage of outliers, but found that the percentages were the same, so I felt this experiment did not make sense and removed it.

```{r, message=FALSE, warning=FALSE}
# check if data is within the outlier bounds for each sample
clean_within_range <- clean_tnbc_data >= clean_lower_bound & clean_tnbc_data <= clean_upper_bound

# sum the count of genes per sample
clean_outlier_percent <- (dim(clean_tnbc_data)[1] - colSums(clean_within_range)) / dim(clean_tnbc_data)[1]

# check if data is within the outlier bounds for each sample
norm_within_range <- normalized_tnbc_data >= norm_lower_bound & normalized_tnbc_data <= norm_upper_bound

# sum the count of genes per sample
norm_outlier_percent <- (dim(normalized_tnbc_data)[1] - colSums(norm_within_range)) / dim(normalized_tnbc_data)[1]

data.frame(rbind(clean_outlier_percent, norm_outlier_percent))
```

## Replicates

I looked for duplicated rows and columns of data and found nothing.

## Design Elements
* Added table of contents with table of contents side bar for easy access.
* Added `flatly` theme and `tango` syntax hightlighting for a more professional look
* Set `df_print` to paged so that I could print bigger dataframes
* Set `code_folding` to show, so that the viewer can toggle the code on and off to go through the analysis quicker.
* Added title, subtitle, author, and date.

## Discussion
Why is the dataset of interest to you?
This area of research is particularly meaningful to me because cancer research was the first field I wanted to enter as a child, and it is still one of the most interesting fields I have done research in. I chose this paper on Triple Negative Breast Cancer in specific because it is a very aggressive subtype with low mortality, meaning there is a lot of recent work done in the field. TNBC is also a primary focus in the lab I am working in, and although it is not my area of research I hear quite a bit about it in journal club. I wanted to choose something outside of the standard tumour sequencing areas, and I thought examining the neutrophils in the blood was an interesting direction I have not heard much about!

What are the control and test conditions of the dataset?
* Control: Healthy Donor (HD) samples
* Condition: metastatic Triple Negative Breast Cancer (mTNBC) samples

How many samples in each of the conditions of your dataset?
* Each condition had 7 samples.

Were there expression values that were not unique for specific genes? How did you handle these?
* There were 3 duplicate genes for `Y_RNA` and 2 for `Metazoa_SRP`.
* Analyzed trends and decided to average them.

Were there expression values that could not be mapped to current HUGO symbols?
* No, each gene was mapped to a HGNC symbol.

Were there any outliers in your dataset? How were they handled in the originating paper? How many outliers were removed?
* Did not remove any outliers, but applied normalization.
* Original paper did not even remove low read counts.

How did you handle replicates?
* There were no replicates.

What is the final coverage of your dataset?
* The final dataset covers 3690 genes and 14 samples.

# References
See [A1_references.bib](https://github.com/bcb420-2025/Katarina_Vucic/blob/main/A1_references.bib) for a full list of references.
