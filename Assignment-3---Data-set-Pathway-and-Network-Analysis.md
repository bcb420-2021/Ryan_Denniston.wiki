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

Apr. 6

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