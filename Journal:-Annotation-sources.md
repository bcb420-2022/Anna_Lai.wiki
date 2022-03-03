# Objective
Find an annotation data set that adds functional, process, location, disease status, etc. to a set of human genes. The selected data set is [miRTarBase](https://mirtarbase.cuhk.edu.cn/~miRTarBase/miRTarBase_2022/php/index.php).

Started: March 01, 2022

Completed: March 01, 2022

Estimated Time: 2.5 hours

Actual Time: 1.5 hours

# Progress
1. Selected a data annotation database [miRTarBase](https://mirtarbase.cuhk.edu.cn/~miRTarBase/miRTarBase_2022/php/index.php) of my own interest. 
2. Explore the data set by looking at what annotation does each miRNA has and the relationship between the miRNAs annotated and known human genes.
3. Answer the questions from the course Quercus page. 

# Results
1. What sort of data is it? What sort of information does it offer us?

    [miRTarBase](https://mirtarbase.cuhk.edu.cn/~miRTarBase/miRTarBase_2022/php/index.php) is a database that 
    annotates miRNA. This gives informative information on miRNA-target interactions (MTIs) and which gene the 
    miRNA targets. Validation methods such as qPCR, a reporter assay, etc. rated from strong to less strong are 
    provided for each miRNA if the information is present. 

2. When and where was it published? Was it published?

    The database was first published in the [2011 paper](hhttps://doi.org/10.1093/nar/gkq1107) on the [Nucleic 
    Acids Research](https://academic.oup.com/nar). 

3. Is this annotation set updated regularly or is it a static source?

    The annotation set is maintained by the researchers over the past decade. There were major updates every two 
    years recently, in 2014, 2016, 2018, 2020, and 2022. The most updated version to date is miRTarBase 9.0 
    published in the [2022 paper](https://doi.org/10.1093/nar/gkab1079). 

4. Where can I find this data? (link to the download web address or ftp site or publication where it can be found)

    Their data can be accessed on their website, [miRTarBase](https://mirtarbase.cuhk.edu.cn/~miRTarBase/miRTarBase_2022/php/index.php). 

5. How is the data formatted and released? Does it exist in some sort of standard file format?

    The data is presented on the website as tables. The users can download the data of the query result of a particular miRNA in csv files. 

6. What identifiers are associated with these annotations?

    For the miRNA, ID in the format of MIRT-numbers, to illustrate, `MIRT000012`, is used. The gene names are gene 
    symbols approved by HGNC, which can be easily queried on another gene database such as [NCBI](https://www.ncbi.nlm.nih.gov/).

# Conclusions
It is the first time I have encountered a different type of database other than gene and protein annotation. miRNA is responsible for regulating gene expression with mRNA. When mutated, it could be cancerous. Hence, I think miRNA database would be helpful in understanding the cancer mechanics and identifying cancer variants caused by miRNA mutation rather than gene mutation. I think miRNA annotation is rather new at this stage, perhaps in the future, there will be a need to reach a consensus on how to give unique identifiers for the miRNAs. For now, the authors seem to be using their own ID. 

# References
* S.D. Hsu, F.M. Lin, W.Y. Wu, C. Liang, W.C. Huang, W.L. Chan, W.T. Tsai, G.Z. Chen, C.J. Lee, C.M. Chiu, C.H. Chien, C.Y. Huang, A.P. Tsou and H.D. Huang*   "miRTarBase: a database curates experimentally validated microRNA-target interactions"   Nucleic Acids Research 2011 Jan;39(Database issue):D163-9. https://doi.org/10.1093/nar/gkq1107
* Huang, H. Y., Lin, Y. C., Li, J., Huang, K. Y., Shrestha, S., Hong, H. C., Tang, Y., Chen, Y. G., Jin, C. N., Yu, Y., Xu, J. T., Li, Y. M., Cai, X. X., Zhou, Z. Y., Chen, X. H., Pei, Y. Y., Hu, L., Su, J. J., Cui, S. D., Wang, F., … Huang, H. D. (2020). miRTarBase 2020: updates to the experimentally validated microRNA-target interaction database. Nucleic acids research, 48(D1), D148–D154. https://doi.org/10.1093/nar/gkz896
* Huang, H. Y., Lin, Y. C. D., Cui, S., Huang, Y., Tang, Y., Xu, J., Bao, J., Li, Y., Wen, J., Zuo, H., Wang, W., Li, J., Ni, J., Ruan, Y., Li, L., Chen, Y., Xie, Y., Zhu, Z., Cai, X., . . . Huang, H. D. (2021). miRTarBase update 2022: an informative resource for experimentally validated miRNA–target interactions. Nucleic Acids Research, 50(D1), D222–D230. https://doi.org/10.1093/nar/gkab1079
