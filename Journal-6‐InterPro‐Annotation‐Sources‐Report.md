Name: Katarina Vucic \
Date: February 21, 2025 - February 23, 2025 \
Estimated Time: 2 hours\
Time Taken: 1.5 hours\
Amount of Time Taken: 19:00 - 20:00 (21), 10:00 - 10:30 (23)

---

## InterPro 

### 1. What sort of data is it? What sort of information does it offer us?

InterPro provides a functional analysis of proteins using their protein sequence (Blum et al., 2024). It classifies them into families and predicts domains and important sites in the protein, using predictive signatures (Blum et al., 2024). These signatures are the unique source of information hosted in the database (Blum et al., 2024).

<img width="1145" alt="Screenshot 2025-02-21 at 7 48 12 PM" src="https://github.com/user-attachments/assets/80c072eb-a4e1-418b-809b-9536f0513242" />

Example output for `P04637`, the Human protein P53.

### 2. When and where was it published? Was it published?

The original publication for InterPro was in December 2000 in *Bioinformatics* and can be accessed [here](https://academic.oup.com/bioinformatics/article/16/12/1145/214673?login=false). The latest, and preferably cited, publication for InterPro was in January 2025 in *Nucleic Acids Research*, and can be accessed [here](https://academic.oup.com/nar/article/53/D1/D444/7905301)
 
### 3. Is this annotation set updated regularly or is it a static source?
 
InterPro is updated regularly, with its last update being November 2024 (Blum et al., 2024). The release notes for each update can be accessed [here](https://www.ebi.ac.uk/interpro/release_notes/).

### 4. Where can I find this data? (link to the download web address or ftp site or publication where it can be found)

The InterPro data can be accessed in a few ways.

InterPro data can be downloaded directly off their website in their [Download](https://www.ebi.ac.uk/interpro/download/) section.

If users only want to find protein information for a few proteins, they can utilize InterProScan. Users can run InterProScan through the [Search](https://www.ebi.ac.uk/interpro/search/sequence/) section of their website to search by protein sequence, text (protein families, domains, proteins, keywords, or GO terms), or by including/excluding domain architecture. 

<img width="1165" alt="Screenshot 2025-02-21 at 7 41 43 PM" src="https://github.com/user-attachments/assets/ba21ee5b-e48f-455e-a528-cd560bc949de" />

Alternatively, they can [download InterProScan](https://www.ebi.ac.uk/interpro/about/interproscan/) and run it directly through the command line.
 
### 5. How is the data formatted and released? Does it exist in some sort of standard file format?

InterPro data can be downloaded as gzips from the [Download](https://www.ebi.ac.uk/interpro/download/) section of their website. It is formatted in different ways depending on what you want to look at. The listing of basic InterPro entry information is stored in a TSV, while the detailed information for each entry is stored in an XML file. 

Additionally, the output of running InterPro in the web can be saved into a TSV, JSON, XML, or GFF file. 

### 6. What identifiers are associated with these annotations?

InterPro stores InterPro accession identifiers, which are standardized accessions representing protein families, domains, and signatures across the 13 databases that InterPro accesses (InterPro, 2024). This solves a key issue in Bioninformatics research, which is the problem of mapping identifiers across databases. 


## References
Apweiler, R., Attwood, T. K., Bairoch, A., Bateman, A., Birney, E., Biswas, M., Bucher, P., Cerutti, L., Corpet, F., Croning, M. D. R., Durbin, R., Falquet, L., Fleischmann, W., Gouzy, J., Hermjakob, H., Hulo, N., Jonassen, I., Kahn, D., Kanapin, A., & Karavidopoulou, Y. (2000). InterPro—an integrated documentation resource for protein families, domains and functional sites. Bioinformatics, 16(12), 1145–1150. https://doi.org/10.1093/bioinformatics/16.12.1145

Blum, M., Andreeva, A., Florentino, L., Chuguransky, S., Grego, T., Hobbs, E., Pinto, B., Orr, A., Paysan-Lafosse, T., Ponamareva, I., Salazar, G., Bordin, N., Bork, P., Bridge, A., Colwell, L., Gough, J., Haft, D., Letunic, I., Llinares-López, F., & Marchler-Bauer, A. (2024). InterPro: the protein sequence classification resource in 2025. Nucleic Acids Research, 53(D1). https://doi.org/10.1093/nar/gkae1082

InterPro. (2024). InterPro Entries : essential information — InterPro Documentation. Readthedocs.io. https://interpro-documentation.readthedocs.io/en/latest/entries_info.html