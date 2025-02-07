Name: Katarina Vucic
Date: February 7, 2025 - 
Estimated Time: 6 hours
Time Taken: 0.5 hours
Amount of Time Taken: 15:15 - 15:45 (7)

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