# Differential Gene Expression 

[Rmd File](https://github.com/bcb420-2021/Ryan_Denniston/blob/main/BCB420_A2.Rmd)

Mar. 14 2021

Estimated Time - 4 hrs

Actual Time - 8 hrs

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

## Conclusions
*overall expression differences consistent with original papers
*some MMPs which were reported as DE in one of the original papers have p-values that our too large, though the majority are consistent with the paper

# ORA 

Mar 15 - 16

Estimated Time - 5hrs

Actual Time - 10hrs

### Objective
* Identify pathways with many under of over expressed genes

### Procedure
* create Thresholded lists for positively and negatively regulated genes for both NSCs and iPSC
* use R package gprofiler2 to perform ORA
* only pathways with less than 300 members considered

### Results 
* No over-enriched pathways or processes for iPSC cells, 1 pathway over-represented in downregulated(relative to healthy cells) NSC gene set, 36 pathways over-represented for upregulated NSC gene set, and 15 over-represented in combined NSC set.
* original paper mostly talks about pathways and processes with > 300 members, many of which are also present in the ORA when all pathways are included in analysis.

## Conclusions
* Results somewhat consistent with original paper, but TGF-B pathways aren't quite the top hits here, though they do show up as very significant.

## References

Ring, K., An, M., Zhang, N., O’Brien, R., Ramos, E., Gao, F., . . . Ellerby, L. (2015). Genomic analysis reveals disruption of striatal neuronal development and therapeutic targets in human huntington’s disease neural stem cells. Stem Cell Reports, 5(6), 1023-1038. doi:10.1016/j.stemcr.2015.11.005

Naphade, S., Embusch, A., Madushani, K. L., Ring, K. L., & Ellerby, L. M. (2018). Altered expression of matrix metalloproteinases and their endogenous inhibitors in a human isogenic stem cell model of huntington’s disease. Frontiers in Neuroscience, 11. doi:10.3389/fnins.2017.00736