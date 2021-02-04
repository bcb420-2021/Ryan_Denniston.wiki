
Estimated Time: 3hrs

### Objective 
* Do tasks in Plagiarism unit
* Review some R units as necessary

### Procedure
* Reviewed Mock Test results
* Read the plagiarism unit and U of T writing centre's plagiarism advice
* Read unit on R scalars and vectors
* Read unit on R dataframes
* Read unit on R lists
* Read unit on sub-setting R objects

### Results

Time: 2hrs 
Jan. 19 -26
#### Mock Quiz Review - main take aways
* log ratio is log(num)/log(denom)
* only need [[ for lists
* put $"colname" before [
* [^A-Z] is not A-Z, ^[A-Z] anchors at the beginning of string

Time: 30 mins
Jan 24.
#### Reference Examples 
* In accordance to the method described by Smith et al.(2013)...
* `# the following 3 lines based on code by user JaneDoe123 on StackOverflow`
* The following paragraphs were retrieved from John Smith's Journal: "blah blah blah"

Time 30 mins
Jan. 24 - 25
#### Scalars and Vectors: new knowledge gained
* numeric values generated using ranged operator are integers, whereas setting variable equal to a number is a float by default
* putting an L after a number ensures it will be an integer
* all elements of a vector must be the same type, or they will be coerced to the most general type ( character in many cases)
* dim(matrix)[1] is number of rows, dim(matrix)[2] is number of columns

Time 15 mins
Jan. 25
#### Data Frames
* RC similar to remote control for row and column indexing order
* Task 1: the colnames and rownames functions return vectors containing the rownames that can be subset to modify names of specific rows

Time 20 mins
Jan. 25
#### Lists
* can contain elements of different type
##### Self Evaluation Questions
* Q1: PlasmidData$Sites is a list
* Q2: x is a vector
* strsplit returns a list so it can have a vector of splits as the last element and isn't forced to make types the same

Time 25 mins
Jan 25
#### Subsetting R objects
* [ can potentially extract a collection whereas [ extracts a single element
* can select rows and columns by name within [ as well as with $
* order sorts, grep returns a vector of indices

### Conclusions
* must always acknowledge when ideas come from somewhere else
* must be careful when dealing with vectors of multiple types in case of unexpected type changes