
Estimated Time: 2hrs

Actual Time: 4hrs

Mar. 22-23, 2021 

## Objective
* perform ranked list ORA using GSEA

## Procedure 
* Obtained GSEA docker file
* ran docker file with docker run -e PASSWORD=**** -v C:\Users\Ryan\documents\BCB420 -p 8787:8787  risserlin/em_base_image
* ran GSEA according to instructions at https://baderlab.github.io/Cytoscape_workflows/EnrichmentMapPipeline/Protocol2_createEM.html

## Results
* We only want to look at smaller genesets between 15 and 200 members because some of the larger genesets are very broad and including these may lead to less meaningful results. We use permutation to create random scrambled genesets out of genes in the list to see how these compare statistically to real genesets. We use the Bader lab geneset since it is updated on a monthly basis which is fairly frequently.
* Top geneset for mesenchymal subtype was "HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION%MSIGDB_C2%HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION" with p-value of 0.000, FDR 0.000, and 2.54 NES. There are 82 genes in the leading edge for this geneset. The top gene for this geneset is FBN1.
* Top geneset for immunoreactive subtype was "HALLMARK_INTERFERON_ALPHA_RESPONSE%MSIGDB_C2%HALLMARK_INTERFERON_ALPHA_RESPONSE" with p-value of 0.000, FDR of 0.000, and -2.86 NES. There are 57 genes in the leading edge of this geneset.The top gene associated with this geneset is GBP4.

## Conclusions
*need .rnk extension
*Epithelial-mesenchymal transition disregulated in mesenchymal cancer subtype, interferon alpha response is main disregulated pathway in the immunoreactive subtype.