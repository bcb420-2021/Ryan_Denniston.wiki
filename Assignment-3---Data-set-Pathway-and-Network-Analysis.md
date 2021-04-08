## Non-thresholded Gene set Enrichment Analysis

Apr. 2 - Apr. 5 2021

Estimated Time: 6hrs

Actual Time: 6hrs

### Objective
* Identify enriched pathways among differentially expressed genes 

### Procedure
* using risserlin/em_base_image
* wrote DE data from previous assignment to file to be reopened for this assignment
* ran GSEA from R with system command

### Results
* Similar results as with thresholded lists



## Cytoscape Visualization

Apr. 5 - Apr. 6 2021

Estimated Time: 2hrs

Actual Time: 10hrs

### Objective 
* Visualize enriched pathways and genes in common between enriched pathways in cytoscape.

### Procedure
* downloaded cytoscape 3.8.2 
* initially unsuccessful running cytoscape from docker
* manually adjusted layout and added node colour legend in cytoscape
* made theme network by grouping nodes of similar pathways in cytoscape.

###Conclusions
* major network themes are Cholesterol Biosynthesis, Translation, Protein Targeting to ER, and some others

## Post Analysis

Apr. 6 -Apr. 7

Estimated Time: 2hrs

Actual Time: 8hrs

###Objective
* Create a network of genes in the Cholesterol Biosynthesis GO pathway to 

### Procedure 
* installed GeneMania Cytoscape app
* created gene network for Extracellular Matrix assembly pathway
* colour nodes by logFC
* showed only physical interaction, co-expression, and co-localization edges
* scaled node size by p value, with larger nodes having a smaller p-value

### Results
*all but 1 gene in ECM pathway downregulated in Huntington's disease samples

### Conclusions
* ECM pathway strongly downregulated in NSCs with Huntington's disease

## References 

McColgan, P., & Tabrizi, S. J. (2017). Huntington’s disease: A Clinical review. European Journal of Neurology, 25(1), 24-34. doi:10.1111/ene.13413

Naphade, S., Embusch, A., Madushani, K. L., Ring, K. L., & Ellerby, L. M. (2018). Altered expression of matrix metalloproteinases and their endogenous inhibitors in a human isogenic stem cell model of huntington’s disease. Frontiers in Neuroscience, 11. doi:10.3389/fnins.2017.00736

Ring, K., An, M., Zhang, N., O’Brien, R., Ramos, E., Gao, F., . . . Ellerby, L. (2015). Genomic analysis reveals disruption of striatal neuronal development and therapeutic targets in human huntington’s disease neural stem cells. Stem Cell Reports, 5(6), 1023-1038. doi:10.1016/j.stemcr.2015.11.005

Shannon, P. (2003). Cytoscape: A software environment for Integrated models of biomolecular Interaction Networks. Genome Research, 13(11), 2498-2504. doi:10.1101/gr.1239303

Subramanian, A., Tamayo, P., Mootha, V. K., Mukherjee, S., Ebert, B. L., Gillette, M. A., . . . Mesirov, J. P. (2005). Gene set enrichment analysis: A knowledge-based approach for interpreting genome-wide expression profiles. Proceedings of the National Academy of Sciences, 102(43), 15545-15550. doi:10.1073/pnas.0506580102

Miller, J. P., Holcomb, J., Al-Ramahi, I., De Haro, M., Gafni, J., Zhang, N., . . . Ellerby, L. M. (2010). Matrix Metalloproteinases are modifiers OF Huntingtin Proteolysis and toxicity in Huntington’s disease. Neuron, 67(2), 199-212. doi:10.1016/j.neuron.2010.06.021