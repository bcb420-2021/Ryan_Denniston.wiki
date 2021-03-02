# STRING

March 2, 2021

Estimated time: 30mins

Actual time: 15mins

## Objective
* Find an annotation resource or database for genes other than GO or reactome

## Procedure
* Searched for gene annotation databases with google, including familiar databases from previous courses and projects

## Results
* STRING is a database that contains data on protein protein interactions for given protein coding genes (link - https://string-db.org/cgi/input?sessionId=inputgtsessionId&input_page_show_search=on)
* STRING also finds pathways that the query protein and interacting proteins may be involved in
* Data is found in text files, with columns 1 and 2 specifying the ensembl ids of the genes for the interacting proteins, and the 3rd column is a score indicating how strong the evidence of interaction is.
* There is also an R package called STRINGdb for retreiving data from this database
* STRING is updated on a regular basis
* The most recent version of this database was published in 2019

## Conclusions
* STRING is a useful databae for determining proteins that a protein from a protein coding gene may interact with. This is especially useful when the protein of interest has little annotation data associated with it. In this case, the proteins involvement in a process could be inferred through the proteins it interacts with. 
* some annotation sources are specific to certain types of transcripts
* some annotation sources may be easier to retrieve data from than others

## References
Szklarczyk, D., Gable, A. L., Lyon, D., Junge, A., Wyder, S., Huerta-Cepas, J., . . . Mering, C. (2018). String v11: Protein–protein association networks with increased coverage, supporting functional discovery in genome-wide experimental datasets. Nucleic Acids Research, 47(D1). doi:10.1093/nar/gky1131