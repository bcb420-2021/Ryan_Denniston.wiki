
[R Notebook](https://github.com/bcb420-2021/Ryan_Denniston/blob/main/BCB420_A1.Rmd)

[HTML File](https://github.com/bcb420-2021/Ryan_Denniston/blob/main/BCB420_A1.html)

# Part 1: Selection of Expression Dataset
Estimated Time: 2 hrs

Actual Time: 6 hrs

Jan. 30 - Feb 2

## Objective
* Find experimental data to process and analyze

## Procedure
* ran new docker image with docker run -e PASSWORD=***** --volume C`:\users\ryan\documents\bcb420:\home\rstudio\projects -p 8787:8787 --name bcb420cont1 bcb420
* use docker start bcb420cont1 to start the image
* searched for datasets on GEO with search terms "RNA-seq stem cells"
* searched for datasets on GEO with search term "RPKM"
* searched with GEOmetadb for stem cell RNA-seq experiments. See R notebook for more details
* copied R notebook from docker using docker cp bcb420cont1:\home\rstudio\BCB420\BCB420_A1.Rmd C:\Users\Ryan\documents\BCB420

## Results

* changed dataset to a different neural stem cell dataset due to insufficient number of replicates for the other neural stem cell experiment: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE74201

## Conclusions
* GEOmetadb can be a more effective tool for searching for datasets meeting specific requirements than the GEO webpage
* Using data from GSE74201

# Part 2: Dataset Normalization
Estimated Time: 1hr

Actual Time: 4hrs

Feb. 19-21

## Objective
* Normalize the RNA-seq data

## Procedure
* Created categories for each treatment so that edgeR can tell which samples were for distinct conditions.
* Normalized Data using edgeR and generated PCA plot showing the distance between the samples
* Compared normalization techniques and results to those used in one of the associated papers(Genomic Analysis Reveals Disruption of Striatal Neuronal Development and Therapeutic Targets in Human Huntington's Disease Neural Stem Cells by Ring et al.(2015)

## Results
* PCA analysis shows significant differences in gene expression between the corrected and diseased NSC cells but not between the corrected and diseased iPSCs, which is consistent with the findings in the associated papers(Ring et al., 2015).

## Conclusions
* Results appear to be consistent with original papers.

# Part 3: HGNC Symbol Verification
Estimated Time:  2hr

Actual Time: 5hrs

Feb. 21-23

## Objective
* Verify that the original gene symbols in the supplemental files are correct and up to date

## Procedure
* Used the R package HGNChelper to check that the current gene symbols are correct, since the supplementary data file didn't have any ensembl ids associated with the genes.
* Identified genes that didn't map to unique symbols

## Results
* Around 409 genes didn't map to any symbol, about 22 didn't map to unique symbols
* Created one output file with only the gene names that mapped to up to date symbols, and another with all genes

## Conclusions
* Genes starting with LOC often don't map to symbols, and excel can automatically convert some gene names to dates

# References
* Naphade, S., Embusch, A., Madushani, K. L., Ring, K. L., &amp; Ellerby, L. M. (2018). Altered expression of matrix metalloproteinases and their endogenous inhibitors in a human isogenic stem cell model of huntington's disease. Frontiers in Neuroscience, 11. doi:10.3389/fnins.2017.00736

* Ring, K., An, M., Zhang, N., O’Brien, R., Ramos, E., Gao, F., . . . Ellerby, L. (2015). Genomic analysis reveals disruption of striatal neuronal development and therapeutic targets in human huntington’s disease neural stem cells. Stem Cell Reports, 5(6), 1023-1038. doi:10.1016/j.stemcr.2015.11.005

* Ziemann, M., Eren, Y., & El-Osta, A. (2016). Gene name errors are widespread in the scientific literature. Genome Biology, 17(1). doi:10.1186/s13059-016-1044-7

* Database, G. (n.d.). GeneCards®: The human Gene Database. Retrieved February 21, 2021, from https://www.genecards.org/

* Home: Hugo Gene Nomenclature Committee. (n.d.). Retrieved February 21, 2021, from https://www.genenames.org/

* PubChem. (n.d.). CHP. Retrieved February 21, 2021, from https://pubchem.ncbi.nlm.nih.gov/gene/CHP

* NCBI. (2018, April 09). Gene frequently asked questions. Retrieved February 23, 2021, from https://www.ncbi.nlm.nih.gov/books/NBK3840/

