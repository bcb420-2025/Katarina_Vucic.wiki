Name: Katarina Vucic \
Date: January 12, 2024, January 13, 2024 \
Estimated Time: 6 hours \
Time Taken: 5.5 hours \
Amount of Time Taken: 11:40 - 13:40 (12), 21:00 - 22:00 (12), 12:30 - 13:30 (13), 20:45 - 21:45 (13), 13:45 - 14:15 (21)

----

## Overview

This journal will be split into 2 main sections: Bioinformatics and R. Since I have more recent experience with R, I have decided to begin with the Bioinformatics module so that I can complete it entirely before the first quiz. Then, I will do the R module (hopefully before the first quiz, time pending), and finally return to both modules after the first quiz, so that I can be more selective with the sections I review before the real quiz.

----

## Bioinformatics

Notes based off [BCB420-2025 GitHub Wiki Page for Bioinfo-Basics](https://bcb420-2025.github.io/Bioinfo_Basics/).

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

> #### Learning Objectives
> After working through this unit you:
> * can find the RefSeq Protein record for the Mbp1 homologue in MYSPE;
> * are familar with the NCBI databases, and how Entrez cross-references them;
> * can confidently apply the correct field codes to search for specific entries.

#### Task 6
* **Access the NCBI website at http://www.ncbi.nlm.nih.gov/**
* **In the search bar, enter mbp1 and click Search.**
* **On the resulting page, look for the Protein section and click on the link. What do you find?** There are 4316 results for mbp1 in the protein section. There is a different result for the protien in each species, the top few are [MBP1, partial [Candida africana]](https://www.ncbi.nlm.nih.gov/protein/KAG8203468.1), [MBP1 [Arabidopsis thaliana]](https://www.ncbi.nlm.nih.gov/protein/AAA85583.1), [MBP1 [Saccharomyces cerevisiae synthetic construct]](https://www.ncbi.nlm.nih.gov/protein/WNF19753.1).

#### Task 7
* Navigate to the [Entrez Help Page](https://www.ncbi.nlm.nih.gov/books/NBK3837/) and read about the Entrez system, especially about: Boolean operators, wildcards, limits, and filters.
* You should minimally understand: How to search by keyword; How to search by gene or protein name; How to restrict a search to a particular organism.

<img width="795" alt="Screenshot 2025-01-12 at 1 22 33 PM" src="https://github.com/user-attachments/assets/ba6ef393-b937-4c96-b072-91d09299e89e" />

#### Task 8
* With this knowledge we can restrict the search to proteins called "Mbp1" that occur in Baker's Yeast. Return to the [Global Search page](https://www.ncbi.nlm.nih.gov/) and in the search field, type:
* Mbp1[protein name] AND "Saccharomyces cerevisiae"[organism]

#### Task 9
* Note down the RefSeq ID and the UniProt (SwissProt) ID of Mbp1 in your journal.
* Follow the link to the RefSeq entry [NP_010227.1](https://www.ncbi.nlm.nih.gov/protein/NP_010227.1).
* Explore the page and explore these links (note the contents in your journal):
  * Under "Analyze this Sequence": [Identify Conserved Domains](https://www.ncbi.nlm.nih.gov/Structure/cdd/wrpsb.cgi?INPUT_TYPE=live&SEQUENCE=NP_010227.1)
  * Under "Protein 3D Structure": [See all 3 structures...](https://www.ncbi.nlm.nih.gov/structure?Db=structure&DbFrom=protein&Cmd=Link&LinkName=protein_structure&LinkReadableName=Structure&IdsFromResult=6320147)
  * Under "Pathways for the MBP1 gene": [Cell cycle - yeast](https://www.ncbi.nlm.nih.gov/biosystems/958?Sel=geneid:851503#show=genes)
  * Under "Related information": [Homologs of the MBP1 gene](https://www.ncbi.nlm.nih.gov/homologene?Db=homologene&Cmd=Retrieve&list_uids=34457)
  * As we see, this is a good start page to explore all kinds of databases at the NCBI via cross-references.

RefSeqID: [NP_010227.1](https://www.ncbi.nlm.nih.gov/protein/NP_010227.1) /
Swiss-Prot: [P39678.1](https://www.ncbi.nlm.nih.gov/protein/P39678.1) /
Conserved Domains: ankryin repeat and KilA-N domain.
Protein Structures: \
<img width="696" alt="Screenshot 2025-01-12 at 1 32 26 PM" src="https://github.com/user-attachments/assets/373f5523-8bc3-48da-847c-f2e6a1b1e8e4" />
Homologs for MBP1: \
<img width="938" alt="Screenshot 2025-01-12 at 1 33 57 PM" src="https://github.com/user-attachments/assets/b86e6f17-f441-4c90-a154-c949660155bd" />

#### Task 10
* Return back to the [MBP1 RefSeq record](https://www.ncbi.nlm.nih.gov/protein/NP_010227.1.
* Find the PubMed link under Related information in the right-hand margin and explore it. These are links that are directly related to the NP_010227 sequence in the database.
* Next follow the link to ["PubMed (Weighted)"](https://www.ncbi.nlm.nih.gov/pubmed?LinkName=protein_pubmed_weighted&from_uid=6320147) which applies a weighting algorithm to find broadly relevant information - an example of literature data mining. PubMed(weighted) appears to give a pretty good overview of systems-biology type, cross-sectional and functional information.
* But it does not find all Mbp1 related literature.
  * On any of the PubMed pages open the Advanced query page and study the keywords that apply to PubMed searches. These are actually quite important and useful to remember. Make yourself familiar with the section on [Search field descriptions and tags](https://www.ncbi.nlm.nih.gov/books/NBK3827/) in the PubMed help document, (in particular [DP], [AU], [TI], and [TA]), how you use the History to combine searches, and the use of AND, OR, NOT and brackets. Understand how you can restrict a search to reviews only, and what the link to Related citations... is useful for[1](https://bcb420-2025.github.io/Bioinfo_Basics/geo2r.html#fn1).
  * Now find publications from anywhere in PubMed with Mbp1 in the title. In the result list, follow the links for the two Biochemistry papers, by Taylor et al. (2000) and by Deleeuw et al. (2008). Download the PDFs, these manuscripts will be needed in a later unit.

----

## R

Notes based off [BCB420-2025 GitHub Wiki Page for R-Basics](https://bcb420-2025.github.io/R_basics/).

### Getting Help for R

Commands:
* `help({func})` or `?{func}`: access help documentation for function func.
* `help.search({term})` or `??{term}`: looks for documentation that matches term in function names, titles, and descriptions across all installed package.
* `apropos({term})`: searches object names that contain the string term (case insensitive).

### Basics of R Syntax

Basic Operators:
* `+`, `-`, `*`, `/`, `^`: add, subtract, multiply, divide, exponent
* `log`: takes the log (base e)
* `%%`, `%/%`: modulo (remainder), integer division
* `TRUE`, `FALSE`, `! TRUE`, `! FALSE`: boolean is uppercase and space between negation and boolean
* `==`, `!=`, `<`, `<=`, `>`, `>=`: binary operators
* `&`, `|`: AND, OR
* `<-`: assignment operator
* `=`: used in function arguments

New things to note:
* If an expression is wrapped in parantheses `(...)`, when it is evaluated it will print its value as well. So `(numbers <- sample(1:20, 5))` will print the value of numbers when run.

### R Scalars and Vectors

Scalar Types: (logical < integer < numeric < complex < character)
* `logical`: boolean values, either TRUE or FALSE (or NA for missing).
* `integer`: whole numbers without decimal points, e.g., 1L, 100L (-L suffix denotes integer).
* `numeric` (or `double`): real numbers with decimal points, e.g., 3.14, -0.01.
* `complex`: numbers with real and imaginary parts, e.g., 1+2i.
* `character`: text strings enclosed in quotes, e.g., "hello", 'world'.

Data Types:
* `scalar`: single value.
* `vector`: ordered sequences of scalars that must all have the same data type, not immutable (can grow and shrink). you can add to any index you would like and R will fill the in-between with NAs.
* `matrix`: vectors for which one or more dimensions have been defined, must all have the same data type.
* `data frame`: spreadsheet like objects, columns are like vectors and all columns must have the same length, but within one data frame columns can have different data types.
* `list`: general collection of data items, they can contain items of any type and kind, including matrices, functions, dataframes, and other lists.

Special Values:
* `NA`: represents missing or undefined data, available for each basic type (NA, NA_integer_, NA_real_, NA_character_).
* `NULL`: represents the absence of an object or an empty set.
* `Inf` and `-Inf`: represent positive and negative infinity.
* `NaN`: stands for "Not a Number", result of undefined mathematical operations.

Commands:
* `length(x)`: length of object x
* `typeof(x)`: returns the type of the 
* `x[i]`: take the ith element of a vector, with 1 being the first element. can also do this with a vector, and it will return the items at the indices in the vector. can do this will negative indices as well, and it will remove those elements. can subset with boolean expressions or by name. calling x[1] is equivalent to x for scalars, it will return the element.
* `as.type(x)`: casts x to type, uses the scalar type hierarchy (raw < logical < integer < numeric/double < complex < character < list).
* `identical(a, b)`: checks if a and b are identical.
* `numL`: to make num an integer put L after it.
* `c(...)`: concatenates elements into a vector.
* `class(x)`: returns the class/type of x.
* `head(x, n)`: returns the n first elements of x.
* `tail(x, n)`: returns the n last elements of x.
* `a:b`: range operator, generates a sequence and returns it as a vector (inclusive).
* `seq(from=a, to=b, by=c)`: generates a sequences from a to b every c elements.
* `summary(x)`: returns basic statistics of a vector x.
* `names(summary(x))`: return names of the statistics generated by summary of x.
* `dim(x)`: returns the dimensions of x. subsetting by a number, dim(x)[i] returns the ith dimension of x.
* `dim(x) <- c(a,b)`: give vector x the dimensions a rows and b columns (elements go r1c1, r2c1, r1c2, r2c2, etc.).
* `matrix(x, nrow=a, ncol=b)`: create a matrix with data x with a rows and b columns.
* `array(x, dim=n)`: create an array with data x and length(data) n.
* `rbind(a, b)`: bind a and b together by the rows.
* `cbind(a, b)`: bind a and b together by the columns.
* `unlist(x)` converts list x to a vector. 
* `strsplit(x, split)`: split string x according to value split and return list y (must unlist to vector), if no split value does nothing. 
* `unique(x)`: pulls out unique elements in x.
* grep(pattern, x): searches for pattern in vector x and returns indices of matches (regex sheet below).
* grepl(pattern, x): searches for pattern in vector x and returns logical vector indicating whether a match was found (regex sheet below).

### Data Frames

Create a data frame: \
```
( plasmidData <- read.table(
                    file.path("data_files","plasmidData.tsv"),
                    sep="\t",
                    header=TRUE,
                    stringsAsFactors = FALSE) )
```
If stringsAsFactors = TRUE, R will convert all strings in the input to factors which may cause problems.

Functions:
* `rownames(df)`: display rownames
* `nrow(df)`: display number of rows
* `ncol(df)`: display number of cols
* `df[{rowname}, ]`: retrieve one row, remove if negative
* `df[ , {colname}]`: retrieve one column, remove if negative
* `rbind(a, b)`: bind a and b together by the rows.
* `cbind(a, b)`: bind a and b together by the columns.

### Lists

Create a list: 
```
pUC19 <- list(size=2686, marker="ampicillin", ori="ColE1", accession="L01397", BanI=c(235, 408, 550, 1647) )
```

To retrieve elements from a column you need to iterate through all list elements (cannot directly access): 
```
plasmidDB <- list()
plasmidDB[["pUC19"]] <- pUC19
lapply(plasmidDB, function(x) { return(x$ori) })
```

### Subsetting and filtering R objects

Subsetting:
* `[]`: extracts one or more elements defined within the brackets.
* `[[ ]]`: extracts a single element defined within the brackets.
* `$`: extracts a single named element.

“Elements” are not necessarily scalars, but can apply to a row, column, or more complex data structure. But a “single element” can’t be a range or collection.

```
plasmidData[1, ] # row 1
plasmidData[c(1, 2), ] # row 1 and 2
plasmidData[c(1, 2, 1, 2, 1, 2), ] # row 1, 2, 1 again (1.1), 2 again (2.1), 1 again (1.2), 2 again (2.2)
plasmidData[ , 2 ] # col 2
plasmidData[, "Name"] # col "Name"
plasmidData$Name      # col "Name"
plasmidData$Ori != "ColE1" # vector of bools
plasmidData$Size > 3000 # vector of bools
plasmidData$Name[plasmidData$Ori != "ColE1"] # rows in col "Name" with col "Ori" not "ColE1"
order(plasmidData$Size) # order results of subset
grep("Tet", plasmidData$Marker) # matches substring and returns a vector of indices
```

### Control Structures of R

Conditional Expressions:
* `!`: not equals
* `==`: equals
* `<`: less than
* `>`: greater than
* `<=`: less than or equal
* `>=`: greater than or equal
* `all`: are all values in the set TRUE
* `any`: are any of the values in the set TRUE
* `exists`: does the object exist
* `is.character`: is the object of type character
* `is.factor`: is the object of type factor
* `is.integer`: is the object of type integer
* `is.null`: is the object null
* `is.na`: is the object NA
* `is.nan`: is the object infinite.
* `is.numeric`: is the object of type numeric
* `is.unsorted`: is the object sorted
* `is.vector`: is the object of type vector

If/else control block:
```
# Code pattern
if (<conditional expression evaluates to TRUE>) {
    <execute this block>
} else if (<expression evaluates to TRUE>) {
    <execute this block>
} else {
    <execute this block>
}
```

The single operators `&` and `|` are vectorizes, whereas the double operators `&&` and `||` short-circuit. Use the single operators for subsetting since they are vectorized, but the double operators in control blocks since they abort after the first TRUE is encountered (singles will throw an error).

If/Else is a vectorized operation!
```
# ifelse - if runif(1) > 0.5 then "pickles" otherwise "cucumbers"
ifelse(runif(1) > 0.5, "pickles", "cucumbers")
```

For control block:
```
# Code block
for (<conditional expression>) {
    <execute this block>
}
```

Example for loop conditions:
* `(i in 1:N) 
* `(fileName in dir())` 
* `(gene in data$name)` 
* `(column in colnames(expressionTable))` 
* `(i in seq_along(v))`: where v is a vector. builds a vector of indeices over its argument, best to use this instead of (i in 1:length(v)) since the latter will include 0.

While control block:
```
# Code block
while (<conditional expression>) {
    <execute this block>
}
```

### R Functions

Functions in R consist of:
* arguments: inputs provided when calling a function.
* parameters: variable names that represent the arguments inside the function.
* return values: outputs produced by the function, which can be assigned to a variable or used directly.

The function definition pattern:
```
<myName> <- function(<myArguments>) {
  # <documentation!>
    result <- <do something with the parameters>
    return(result)
}
```

Functions can be built-in (predefined in R  like `cos()`, `log()`) or user-defined (created by users).

Functions are called by their name, followed by arguments in parentheses:
* positional arguments: `add(3, 5)`
* named arguments: `complex(real = 0, imaginary = pi)`
* mixed arguments: `complex(1, imaginary = pi)`


```
cos(pi) # -1 
sin(30 * pi / 180) # 0.5 (convert degrees to radians first)
exp(1) # 2.718282 (e)
log(e) # 1 (natural log by default)
log(1000) / log(10) # 3 (convert to base 10)
log(1000) / log(2) # 10 (convert to base 2)
complex(real = 0, imaginary = pi)  # 0+3.141593i
```

Function Arguments:
* default (in order) values are used when arguments are not explicitly provided.
* named arguments allow you to switch up the order.
* argument abbreviations are allowed but poor practice.
* if not all provided, function will use the default, and if no default it will return an error.
* [~] type only function name in the command line to get code (or alt listed below)

S3 Methods (if [~] gives UseMethod()): 
* from R's S3 object oriented system, also called a "generic"
* dispatches to more specific code, depending on the type of the paramete it is being given.
* `methods({function})`: shows specific methods that are defined
* `getAnywhere({function}.{class})` shows code for method

Primitives (if [~] gives .Call(C_)): 
* functions that are compiled in C programming language for efficiency.
* need to google search these.

### R Plots

Base Plots:
* `plot()`
* `pie()`
* `hist()`
* `stripchart()`
* `stem()`
* `barplot()`
* `boxplot()`

Code:
* `plot(x, y)`: creates scatterplots for x and y data.
* `rug(x)`: add rug representation for additional visualization.  
* `barplot(table(round(y)))`: visualize data frequency of y.
* `hist(x, breaks=5)`: creates histograms with x data and 5 breaks.  
* `stripchart(x, add=TRUE)`: overlay stripchart for extra detail.   
* access histogram data using `hist()` output (like `info$counts`).   
* `boxplot(x)`: visualize data distribution of x.  
* `colors()`: full list of names colors.

Colors in Plots:  
* define colors by numbers (`col=1` for black, `col=4` for blue).  
* use named colors (`"red"`, `"firebrick"`, `"goldenrod"`).  
* hex-triplets define colors in R as `#RRGGBB` (RGB values) or `#RRGGBBAA` (RGB with transparency A).
* built in color palettes (`rainbow()`, `cm.colors()`, `topo.colors()`, `terrain.colors()`, `heat.colors()`).
* `RColorBrewer` library has palettes as well.

### Regex
![image](https://github.com/user-attachments/assets/895869d8-5270-413f-bf38-fabfa0e3135d)

### Coding Style

Refer to [BCB420 2025 GitHib Wiki Page R Coding Style](https://bcb420-2025.github.io/R_basics/r-code-style.html).