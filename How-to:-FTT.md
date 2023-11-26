In this short "How To" I want to give example code for a simple search for fixing taxa and check if the given data set is fixing taxon traceable, and hence phylogenetic decisive. 

**Note: I only refer to the case `c=4`, e.g. using the quadruples.** The R-package allows for `c>4`, but I refer here only to the biological meaningful case of `c=4` with quadruples, searching for phylogenetic decisiveness. 

# Step 1: Load data
To use the FTT package, you need to prepare your input in the following way: 
- simple text file
- each row represents one known tree = one set of taxon sets
- input taxa can be numeric or character or mixed 
- taxa with the tree must be seperated by a symbol, e.g. "_" or "-". You need to use the same symbol for all input trees.   

For example, you could have a text file with 11 sets of taxon sets, each of length 4 ("quadruples"), a total of 6 different taxa, and each taxa seperated by "_" (check out the example data sets of the package). Note: in this example, all taxon sets are already of length 4. This is not necessary, all taxon sets with 4 or more taxa will be used. 

To load the data into R, you can use `FTT_createInput()`, indicating the full path and file name of your text file and the symbol used to seperate the taxa. In R, this function will create a list with the following five elements:

-   raw input: data as given in the txt file
-   input quadruples: input data transformed into quadruples only (in case a bigger set was given as input, e.g. a taxon set with 6 taxa)
-   input ordered: data transformed to quadruples, and taxa ID forced to numeric and ordered hierarchically
-   data: all possible quadruples given the taxon set with status information (quadruples as input available, quadruples not in input = unresolved). In addition, for each quadruples all possible triples are listed
-   taxa: data table used for transformation, taxaID denotes the original input taxaID (as in input_raw & input_quadruples), NR is the ordered number of this taxon (as in input_ordered & data)

# Step 2: Some initial checks

In our paper, we describe some bounds of fixing taxon traceability. The function `FTT_initialCheck()` checks the input data for those known bounds and reports if running the FTT algorithm would be meaningful or useless, as some restrictions are already met. 

# Step 3: Testing the sets for FTT

In the R-package, there are two implementation of the same FTT algorithm available: 

- *green algorithm*, `FTT_algorithmGreen()`: uses the input quadruples and checks if this resolved quadruple can be used to resolve a missing quadruple. 
- *red algorithm*, `FTT_algorithmRed()`: uses the missing/unresolved quadruples and checks if it can be resolved. 

The are basically the same, but the run time differs, depending on your input data. E.g., if there are only a few missing quadruples, then the red one will be faster. 

In both FTT algorithms, the output is a `data.table` containing all possible quadruples with a status entry (input, solved, unresolved) and the used fixing taxon in case of a resolved one. The round number indicates how many times the loop of the algorithm was running. While the main result is the same for red and green, the rounds will slightly differ: in the *red algorithm*, the round indicates the number of times a started the `foreach` loop, in the *green algorithm* its the combination of the `for` loop and the tested taxa (all taxa are tested in a certain order).

# Step 4: Run NRC 

In case of all quadruples having status input or solved, the set is also phylogenetic decisive. 

In case of remaining unresolved quadruples, the algorithm cannot ensure none-decisiveness. Then you can try to test for decisiveness using `FTT_findNRC()`, an R-adaption of the No-Rainbow-Coloring (NRC) algorithm of [Parvini, Braught, and Fernańdez-Baca](https://ieeexplore.ieee.org/document/9616390). The output of the `FTT_findNRC()` algorithm is a list of the last round. In case of a break its the first NRC coloring found, otherwise its the last RC coloring. The first element is the coloring by taxa, the second element the colored quadruples and the last the result (*fail*: no NRC, *NRC*: NRC found).
 



