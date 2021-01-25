This is the wiki page for Ryan Denniston where my Course Journal can be found.

# Journal

## Entry 2 - General Course Prep and R Refresher

Estimated Time: 3hrs

### Objective 
* Do tasks in Plagiarism unit
* Review some R units as necessary

### Procedure
* Read the plagiarism unit and U of T writing centre's plagiarism advice
* Read unit on R scalars

### Results

#### Reference Examples 
* In accordance to the method described by Smith et al.(2013)...
* `# the following 3 lines based on code by user JaneDoe123 on StackOverflow`
* The following paragraphs were retrieved from John Smith's Journal: "blah blah blah"

### Conclusions
* must always acknowledge when ideas come from somewhere else


## Entry 1 - Course Set Up

### Objective
* set up course repository and wiki page
* set up docker

### Procedure
* Accepted invitation to organization
* Set up wiki and repository and added links to main student wiki page
* Attempted to run setup commands for docker in ubuntu shell for windows but it didn't work, commands worked in windows power shell
* Created Docker Image using command docker build -t bcb420 -f BCB420DockerFile . in windows power shell
* Created Container using command docker run -e PASSWORD=***** -v C:\Users\Ryan\documents\BCB420 -p 8787:8787 bcb420 in windows power shell
* Tested that container works by going to localhost:8787 in Firefox

### Results
* going to localhost:8787 and entering the password brought me to Rstudio in browser

### Conclusions
* docker command currently only seem to work in windows shell
* setup appears to be successful