# Objective
Perform enrichment analysis on a given list of genes and investigate the data by answering the guiding questions. 

Started: March 05, 2022

Completed: March 05, 2022

Estimated Time: 3 hours

Actual Time: 1 hour

# Progress
* Download [gene list](https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt) file from GitHub. Navigate to [g:profiler website](https://biit.cs.ut.ee/gprofiler/gost). 
* Select the search criteria as instructed, data sources from GO Biological process, Reactome, and Wiki pathways. However, I couldn't find a place for the selection `Multiple hypothesis testing - Benjamini hochberg`.
* To find the number of genes that are in both the query and the term, click the small arrow on the stats page and report the number observed in the column `T AND Q`. 
* Ran the query again with Significance threshold = Benjamini-Hochberg FDR.
* Ran the query again with Human phenotype ontology for question 5.

# Results
1. What is the top term returned in each data source?

    Top Term resulted in Go is Immune response, Term ID: `GO:0006955`; Reactome is 
    Immune System, Term ID: `REAC:R-HSA-168256`; Wiki pathways is Allograft Rejection, 
    Term ID: `WP:WP2328`.

2. How many genes are in each of the above genesets returned? 

* The number of genes in GO Term Immune response: 251.
* The number of genes in Reactome Term Immune System: 218.
* The number of genes in the WiKi pathway term Allograft Rejection: 31.

3. How many genes from our query are found in the above genesets?

* The number of genes in GO Biological process genesets: 424.
* The number of genes in Reactome genesets: 331.
* The number of genes in the WiKi pathway genesets: 286.

4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?

    Yes, limiting the number of genes evaluated will change the top-terms resulted from 
    GO and Reactome but not Wiki Pathway. The new top Term resulted in Go is antigen 
    processing and presentation, Term ID: `GO:0019882`; Reactome is Immunoregulatory 
    interactions between a Lymphoid and a non-Lymphoid cell, Term ID: `REAC:R-HSA- 
    198933`; Wiki pathways is the same as before, Allograft Rejection, Term ID: 
    `WP:WP2328`.

5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?
   
    From the given 485 genes, the top term search in the HP term is increased 
    inflammatory response. Thence, I suspect this gene list is associated with  Epithelial 
    Ovarian Cancer, which inflammation is the cause and initiation of cancer (Savant, S. S. et al, 2018).

    Updated March 08: Immune covariance cancer is likely the subtype that is represented by this gene set as discussed in class.

    

6. Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?

    TFEC is not associated with the top terms from the three data sources, GO, Reactome, 
    and Wiki pathway. It is associated with response to stimulus, response to stress, 
    cellular response to stimulus, positive regulation of the biological process, and 
    more in GO analysis, but no terms are found to be associated with TFEC using 
    Reactome and Wiki Pathways. 

# Conclusion
Analysis of gene function with g:profiler is a convenient tool to identify the biological process or pathway the genes of interest are associated with. It is an interesting observation that the top gene TEFC is associated with fewer terms than LILRB4, a gene that is ranked lower than TEFC in the result. 

# References

Savant, S. S., Sriramkumar, S., & O'Hagan, H. M. (2018). The Role of Inflammation and Inflammatory Mediators in the Development, Progression, Metastasis, and Chemoresistance of Epithelial Ovarian Cancer. Cancers, 10(8), 251. https://doi.org/10.3390/cancers10080251

Uku Raudvere, Liis Kolberg, Ivan Kuzmin, Tambet Arak, Priit Adler, Hedi Peterson, Jaak Vilo: g:Profiler: a web server for functional enrichment analysis and conversions of gene lists (2019 update) Nucleic Acids Research 2019; doi: 10.1093/nar/gkw199
