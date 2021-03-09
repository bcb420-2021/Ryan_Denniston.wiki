March 8, 2021

Estimated time: 30mins

Actual time: 1hr 30mins

## Objective
* Perform functional enrichment analysis on the genes provided in genelist.txt

## Procedure
* Pasted genes into the query field of g:Profiler, set significance threshold to Benjamini-Hochberg FDR, set data sources to only reactome, GO Biological Processes, and Wiki Pathways, all other arguments set to default. 
* Inpsected Query results

## Results
* The top term returned by GO was "immune response", the top term returned by Reactome was "Immune System", and the top term returned by Wiki Pathways was "Allograft Rejection"
* 283 genes are associated with the GO term "immune response", 222 genes are associated with the Reactome term "Immune System", and 33 genes are associated with the Wiki Pathways term "Allograft Rejection".
* 427 genes were found in the GO dataset, 330 were found in the Reactome Dataset, and  272 genes were found in the Wiki Pathways dataset.
* This changed the result for the GO and Reactome, now the top terms are "cellular response to interferon-gamma" and "Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell" respectively.
* This list most likely represents the immunoreactive expression subtype.
* TFEC is associated with the the GO:BP terms "response to stimulus", "response to stress", and "cellular response to stimulus". It is not associated with any Reactome or Wiki Pathways terms.

## Conclusions
* The genes in the list appear to mostly be associated with immune functions.

## References
Chen, G. M., Kannan, L., Geistlinger, L., Kofia, V., Safikhani, Z., Gendoo, D. M., . . . Waldron, L. (2018). Consensus on Molecular Subtypes of High-Grade Serous Ovarian Carcinoma. Clinical Cancer Research, 24, 5037-5047. doi:10.1158/1078-0432.CCR-18-0784

Raudvere, U., Kolberg, L., Kuzmin, I., Arak, T., Adler, P., Peterson, H., &amp; Vilo, J. (2019). G:Profiler: A web server for functional enrichment analysis and conversions of gene Lists (2019 update). Nucleic Acids Research, 47(W1). doi:10.1093/nar/gkz369