# Part 1 Selection of Expression Dataset
Estimated Time: 2 hrs
Actual Time: 6 hrs
Jan. 30 - Feb 2

[R Notebook](https://github.com/bcb420-2021/Ryan_Denniston/blob/main/BCB420_A1.Rmd)

## Objective
* Find experimental data to process and analyze

## Procedure
* made new docker image with docker run -e PASSWORD=***** --volume C`:\users\ryan\documents\bcb420:\home\rstudio\projects -p 8787:8787 --name bcb420cont1 bcb420
* use docker start bcb420cont1 to start the image
* searched for datasets on GEO with search terms "RNA-seq stem cells"
* searched for datasets on GEO with search term "RPKM"
* searched with GEOmetadb for stem cell RNA-seq experiments. See R notebook for more details
* copied R notebook from docker using docker cp bcb420cont1:\home\rstudio\BCB420\BCB420_A1.Rmd C:\Users\Ryan\documents\BCB420

## Results
* found RNA-seq data from epithelial cells of smoker, will keep for now but will keep looking for a more interesting dataset https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE162902
* found better dataset on neural stem cells https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE84166

## Conclusions
* GEOmetadb can be a more effective tool for searching for datasets meeting specific requirements than the GEO webpage