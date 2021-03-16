# Differential Gene Expression 

Mar. 14 2021

Estimated Time - 4 hrs

Actual Time - 

## Objective 
* Identify genes that have significantly different expression levels between treatments

## Procedure
* Started bcbcont1 container using docker GUI
* Errors occured when trying to set rownames for a matrix for the heatmap due to duplicated symbols in the dataset that were not duplicated before updating symbols to their most up to date versions. These rows were removed and the new dataset was written to file.
* created heatmap with ComplexHeatmap to visualize expression
* used glmFit from edgeR
* did separate DE analysis for the different cell types. 

## Results
* Heatmap initially shows significant differences between cell types, smaller differences between disease states 
* 370 DE genes for iPSC cells, 2202 DE genes for NSC cells
