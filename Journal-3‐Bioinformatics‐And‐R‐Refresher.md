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
> This unit will:
> * Introduce principles of storing data in different formats and principles of supporting storage, maintenance, and retrieval with different tools;
> * Implement relational data models as lists of data frames in R;
> * Develop code for this purpose and teach how to work with such code;
> * Find the closest homologue of Mbp1 in MYSPE.

### Bioinformatics Databases


### The NCBI Database and Services


### Miscellaneous Databases for Bioinformatics


### Data Integration


### Expression Analysis


### The NCBI GEO Gene Expression Database


### Discovering Differentially Expressed Genes


### Multiple Testing and Significance


### GEO2R

