Name: Katarina Vucic \
Date: January 12, 2024 \
Estimated Time: 6 hours \
Time Taken: __ hours \
Amount of Time Taken: 11:40-__

----

## Overview

This journal will be split into 2 main sections: Bioinformatics and R. Since I have more recent experience with R, I have decided to begin with the Bioinformatics module so that I can complete it entirely before the first quiz. Then, I will do the R module (hopefully before the first quiz, time pending), and finally return to both modules after the first quiz, so that I can be more selective with the sections I review before the real quiz.

----

## Bioinformatics

### Abstractions for Bioinformatics

> #### Learning Objectives
> After working through this unit you:
> * can describe what the purpose of an abstraction is;
> * have encountered common abstractions for bioinformatics;
> * are able to come up with examples for "numerically controlled vocabularies" and "synonym constrained vocabularies";
> * have thought about an abstraction for a complex biological situation; 
> * are able to contrast your solution to the canonical approach.

**Abstraction** is a process where general rules and concepts are derived from the use and classifying of specific examples, literal signifiers, first principles, or other methods. In bioinformatics, we create concepts which map to biological entities in a meaningful way that we can represent in  a computer, so that we can make connections and map the conclusions back to its biological entities. To structure an abstraction, we need to define labels and structure relationships.

Common Abstractions: \
<img width="543" alt="Screenshot 2025-01-12 at 12 04 09 PM" src="https://github.com/user-attachments/assets/79a08c6f-e876-4059-a6fa-73a2c1ad5762" />

**Numerically Controlled Vocabulary**: a number is defined that uniquely represents the items. this approach requires that such unique numbers exist, or can be computed. if there exists unique numbers, they are the ideal solution. ex. for a chemical element, we can identify by the number of protons (hydrogen 1, helium 2, etc.).

**Synonym Constrained Vocabulary**: use only one form of the string in a database. this approach requires that labels are defined, that a mechanism exists to accept instances of these labels and reject others and that they are known to those who use the abstraction. ex. for a chemical element, we can only use "hydrogen" and prohibit other forms.

**Ontology**: a set of terms (from a controlled vocabulary) and a set of relationships between them. they often represent knowledge bases, they define the semantics of the domain under analysis. this makes them useful for exchanging data between different databases.

#### Task 1
It is common for transcription factors to stimulate or repress the expression of other transcription factors, which in turn act on the expression of more proteins. In addition, proteins that catalyze post-translational modifications can play an important role in such regulation. Assume you would like to store facts about this situation. What abstraction could you design?
1. **Think about the actors and their roles in this process.**
    We can construct this as a weighted directed network, with nodes for transcription factors and proteins and edges between transcription factors and proteins that affect expression. If node A increases expression of node B, then there is a positive weight corresponding to the magnitude of the effect, and if node A decreases expression of node B there is a negative weight corresponding to the magnitude of the effect.
2. **Then define what is essential.The common abstraction for this is a "gene regulatory network", a graph in which the nodes are gene labels and the edges define a relationship that is either activating or repressing. The individual facts are represented as the existence of nodes and edges, and as attributes to nodes and edges.**
3. **Now ask yourself: can this abstraction represent all types of facts? Is this abstraction what you came up with? Is your idea different? Better?**
    I came up with the same abstraction, although mine is more in detail.

### Storing Data

> #### Learning Objectives
> After working through this unit you:
> * can recommend alternatives for storing data, depending on the context and objectives;
> * can create, edit and validate JSON formatted data;
> * have practiced creating a relational database as a list of dataframes;
> * can query the database directly, and via cross-referenc ing tables;
> * have discovered the closest homologue to yeast Mbp1 in MYSPE;
> * have added key information about this protein to the database;

Storage Methods:
* text files
* spreadsheets (excel, google sheets)
* R objects (tables, dataframes)
* database systems (MySQL, PostgreSQL)

Aims of Data Storage:
* scalability: ability to scale with your project, hold lots of information.
* concurrency: when several users need to access data at the same time, need to be able to handle several connections.
* ACID compliance:
  * **atomicity**: each transcation is handled "indivisibly", either succeeds fully or not at all.
  * **consistency**: any transcation will bring the database from one valid state to another.
  * **isolation**: any concurrent execution of transcations results in the exact same database state as if transactions would have been executed serially (one after another).
  * **durability**: a committed transaction remains permanently committed, even in the event that the database crashes or later errors occur.

#### Task 3
* Open RStudio and load the ABC-units R project. If you have loaded it before, choose File → Recent projects → ABC-Units. If you have not loaded it before, follow the instructions in the [RPR-Introduction unit](http://steipe.biochemistry.utoronto.ca/abc/index.php/RPR-Introduction).
* Choose Tools → Version Control → Pull Branches to fetch the most recent version of the project from its GitHub repository with all changes and bug fixes included.
* Type init() as requested.
* Open the file BIN-Storing_data.R and follow the instructions.

### Bioinformatics Databases

> #### Learning Objectives
> After working through this unit you:
> * can define the four ACID requirements for tranactional integrity of databases;
> * are familar with a spectrum of database and Web service offerings in bioinformatics.

#### Task 4
* Read the introductory notes on [construction principles for large, multi-user, scalable database systems](https://bcb420-2025.github.io/Bioinfo_Basics/boris_docs/BIN-Databases.pdf).
* Visit the current [Database Issue of NAR](https://academic.oup.com/nar/issue/49/D1) and browse the titles.
* Read the editorial article in this issue: Galperin et al. (2017) The 24th annual Nucleic * Acids Research database issue: a look back and upcoming changes. Nucleic Acids Res 45:D1-D11. (pmid: 28053160) [ [PubMed](https://www.ncbi.nlm.nih.gov/pubmed/28053160) ][ [DOI](https://academic.oup.com/nar/article/45/D1/D1/2770636) ] [Abstract]
* Visit the current [Web Service Issue of NAR](https://academic.oup.com/nar/issue/49/W1) and browse the titles. Read the editorial article on this issue.

<img width="593" alt="Screenshot 2025-01-12 at 12 54 47 PM" src="https://github.com/user-attachments/assets/20da246f-84a2-45d5-872a-e0aac85ee10d" />

**Interfaces**:
* users are provided with a GUI for easy access.
* applications need an API to call the database system.
* other information systems may need access through code libraries.
* the database administrator uses a command line interface to manage user priveledges, install new schemata, deploy procedures, etc.

**Query System**: 
* evaluates all interation requests, translates them into correct and consistent commands for the actual storage engine.

**Storage Management**: 
* responsible to effect the actual transactions of the data: adding new data, modifying existing records, deleting data, or retrieving data according to complex relationships. 
* need to implement ACID, from previous section.

**Data Objects**:
* index tables that allow fast, scalable retrieval of data items.
* stored procedures or scripts that perform complex database operations.
* data dictionary that describes the nature of the tables, holds user login and privilege info, and records key configuration settings.

**Primary Databases** are archives of experimental results:
* GenBank: nucleic acid sequences
* dbEST: expressed sequence tags (mRNA fragments)
* PDB: macromolecular structure
* PubMed: publications

**Secondary Databases** curate compilations and interpretations:
* SwissProt: protein sequence and annotation
* RefSeq: a non-redundant, annotated set of sequences at GenBank
* UniGene: clusters of ESTs
* PDBsum: structure annotations
* KEGG: pathways curated from review articles
* OMIM: genetic disease reviews


### The NCBI Database and Services


### Miscellaneous Databases for Bioinformatics


### Data Integration


### Expression Analysis


### The NCBI GEO Gene Expression Database


### Discovering Differentially Expressed Genes


### Multiple Testing and Significance


### GEO2R

