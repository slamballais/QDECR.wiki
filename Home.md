QDECR allows for vertex-wise analyses in the R environment. The cerebral cortex can be studied by computing the surface-based maps through tools like Freesufer. Subsequent analysis is often limited by the extent to which the statistical suite was written. To remove any limitations on the analysis side, we developed QDECR, an R package that links surface-based analyses to the functionality of R, a statistical programming language. 

At its core, QDECR is a modular pipeline that:
1. Runs vertex-wise analyses
2. Allows for post-processing steps within R

The core QDECR function follows a number of steps:
1. Checking the input arguments
2. Preparing the statistical model
3. Loading the vertex-wise data
4. Running the statistical model per vertex
5. Applying any corrections over the surface
6. Saving out all the statistics

**Modularity**
Due to its modular structure, it is relatively easy to implement vertex-wise analyses with previously unimplemented statistical methods. At most, developers only have to program steps 2, 4 and potentially 6. Currently, GLM (generalized linear model) is implemented, and a C++-based version of OLS is used for fast OLS (ordinary linear regression). 

**The R framework**
R is a programming language with extensive functionality related to statistical analyses. QDECR is written to capitalize on some of this functionality, including:
* Handling missing data, e.g. via multiple imputation
* Usage of interaction terms, splines, polynomial terms, etc.
* AsIs ('as is') treatment of data within formulas, i.e. being able to manipulate the data while specifying the formula

**Missing data**
R features many packages to handle imputation of missing data. However, all these packages output the imputed data in different formats, which complicates typical analyses. QDECR solves this problem by internally converting the different formats to a unified format. The GLM (and fast OLS) implementations also feature pooling of the statistics based on Rubin's rules. Data provided in list or data frame format is always handled, and imputed datasets from the following functions/packages are also handled without problems: [Amelia::amelia], [mi::mi], [mice::mice], [missForest::missForest], [Hmisc::aregImpute]
