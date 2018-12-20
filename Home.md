# Overview
`QDECR` allows for surface-based vertex-wise analyses in the `R` environment. 

The cerebral cortex can be studied by computing surface-based maps through tools like Freesurfer. Statistical tools have been developed specifically for surface-based analysis, but these are often limited in their scope due to being developed for a single purpose. We aimed to remove any limitations on the analyses by developing `QDECR`, an `R` package that performs surface-based analyses using `R`, a statistical programming language. We designed `QDECR` to utilize as many features of `R` as possible.

### Structure 

At its core, `QDECR` is a modular pipeline that:
1. Runs vertex-wise analyses
2. Allows for post-processing steps within `R`

The core `QDECR` function follows a number of steps:
1. Checking the input arguments
2. Preparing the statistical model
3. Loading the vertex-wise data
4. Running the statistical model per vertex
5. Applying any corrections over the surface
6. Saving out all the statistics

### Modularity

The package was developed with two audiences in mind: 
* Researchers: Those that want to perform surface-based analyses. We have created `R` functions that are easy to use, and use the same style as other `R` functions. New users to `R` should be able to pick up `QDECR` as fast as any other statistical tool within `R`.
* Developers: Those that want to apply new methods to surface-based analysis. The functions written for researchers are simple wrappers around the workhorse of the package: the `QDECR` function. Due to its modular structure, it is relatively easy to implement vertex-wise analyses with previously unimplemented statistical methods. At most, developers only have to program steps 2, 4 and potentially 6. 

The `QDECR` package ships some tools for developers to rewrite existing `R` functions into `QDECR`-friendly code. Future versions of `QDECR` will hopefully streamline this process even further.

***

# Functionality

### Builds upon `R`

`R` is a programming language with extensive functionality related to statistical analyses. `QDECR` is written to capitalize on some of this functionality, including:
* Working with imputed missing data
* Straightforward formula definition
* Usage of interaction terms, splines, polynomial terms, etc.
* `AsIs` ('as is') treatment of data within formulas, i.e. being able to manipulate the data while specifying the formula

All these features can be found in `QDECR`.

### Has no problem analyzing imputed data

`R` features many packages to handle imputation of missing data. However, all these packages output the imputed data in custom formats, which complicates typical analyses. `QDECR` solves this problem by internally converting the data to a general format. The `GLM` (and fast `OLS`) implementations also feature pooling of the statistics based on Rubin's rules. Data can be provided as a `list` or `data.frame`, and imputed datasets from the following functions/packages are also handled without problems: `Amelia::amelia`, `mi::mi`, `mice::mice`, `missForest::missForest`, `Hmisc::aregImpute`

### Utilizes `R` formula objects

Nearly all statistical model functions in `R` utilize `formula` objects. The `formula` object allows users to generate design matrices for subsequent analysis through straightforward syntax:

`Y ~ a + b`

Lets deconstruct this:
* `Y`: The outcome (AKA dependent variable AKA label)
* `~`: Denotes the left-hand side versus the right-hand side of the formula
* `a + b`: The additive effect of determinants `a` and `b` (AKA independent variables AKA features)

This format allows users to use simple pseudo-math to generate complicated design matrices. `R` handles design making for incomplete data, conversion of categorical variables to e.g. dummy variables, etc.

`QDECR` uses the `formula` object to allow users to easily create design matrices. It further extends this functionality by explicitly including the vertex measure as a variable in the formula:

* Cortical thickness as outcome: `QDECR_thickness ~ a + b`
* Cortical thickness as feature: `a ~ QDECR_thickness + b`

### Provides functionality for interaction terms, splines, polynomials, `AsIs` treatment, etc.

`R` also allows users to apply more complicated formulas:
* Interaction terms: `Y ~ a:b`
* Main effects and interaction: `Y ~ a * b` [equivalent to `Y ~ a + b + a:b`]
* Polynomials: `Y ~ a + poly(a, 2)`
* Splines (e.g. from the `splines` package): `Y ~ bs(a, 3)`

Furthermore, `R` features `AsIs` treatment of objects, meaning that variables can be manipulated within the `formula` object itself using `I()`. This allows users to do all kinds of things in the formula itself, including:
* Quadratic terms: `Y ~ a + I(a^2)`
* Standardizing a variable: `Y ~ I(scale(a))`
* Combining variables: `Y ~ I(a + 2*b)`

By extension, `QDECR` has all these features.

### Ready for Big Data

`QDECR` was originally written for the Generation R Study and the Rotterdam Study, two population-based studies in Rotterdam, The Netherlands. Both studies feature thousands of subjects. `QDECR` has two features that help facilitate analyses with such sample sizes:
* File-backed matrices
* Multi-threaded performance

**File-backed matrices**
Loading all the vertex data into `R` for thousands of participants requires lots of GBs of RAM. `QDECR` uses the `bigstatsr` package to store the data into file-backed matrices, which means the data is stored on-disk rather than in RAM.

**Multi-threaded performance**
We incorporated multi-core functionality using the `parallel` and `foreach` packages. Users can define the `n_cores` argument, and `QDECR` will parallellize loading the vertex data and running the analyses over the cores.

***

# Requirements

(This section will be expanded)

* Linux OS
* Freesurfer installment
* `R` (version 3.5 or higher)
* A number of `R` packages (will be installed alongside `QDECR`)
* Data processed through Freesurfer

***

# Tutorial

Open `R`. Make sure the `devtools` package is installed, and install or load the `QDECR` package:

    install.packages(devtools) # only do this once

    library(devtools) # do this at the start of every new R sessions

    devtools::install_github("slamballais/QDECR") # only do this once

    library(QDECR) # do this at the start of every new R sessions

Further steps (this section will be expanded):

* Loading data into `R`
* Making sure all global variables are defined properly and everything is there
* Example run of `QDECR` with cortical thickness as the outcome
* Example post-processing
* Example multi-core and shared memory usage
* Example of more complicated formulas

# Other information

### Authors
* **Ryan Muetzel** [RM] (github: muet0005) [r.muetzel(a)erasmusmc.nl]: Creator of the package; main programmer of v1.0; developer of v2.0
* **Sander Lamballais** [SL] (github: slamballais) [s.lamballaistessensohn(a)erasmusmc.nl]: assistant programmer of v1.0; developer and lead programmer of v2.0

### History
* **v0.1**: In 2016, RM attempted to utilize the `R` framework for vertex-wise analyses. The code went unpublished, but was used internally at the Erasmus MC University Medical Center in Rotterdam for the Generation R Study. RM used the nomer `QDECR` because it was meant to act as an analoge of the `QDEC` suite.

* **v1.0**: In 2017, RM and SL restructured `QDECR`, a more stable, much faster and more user-friendly version. It also handled imputed datasets fairly well. It was the first version to use `C++`-based `OLS`. The package is available at github.com/muet0005/QdecR. 

* **v2.0**: In 2018, RM and SL redesigned `QDECR` from the ground up, introducing a modular design to better utilize the features of `R`. The version was even more stable and user-friendly, with input checks, formula objects, vertex data used as a non-outcome variable, extending from `OLS` to `GLM`, a different back-end for the file-backed matrices, and redesign of the parallel computation. It was also the first version to incorporate post-processing functions, descriptive tools and plotting tools.

### Acknowledgements
RM was funded through the Sophia Foundation (RM: Stichting Vrienden van het Sophia project S18-20) and the Erasmus University Rotterdam (EUR Fellowship). SL was funded by the European Research Council under the European Union's Horizon 2020 research and innovation programme (project: ORACLE, grant agreement No: 678543, PI: M. Arfan Ikram). The authors would like to Henning Tiemeier and M. Arfan Ikram for their input and support for this project and all related projects. The authors also want to thank Tonya White and Hanan El Marroun for their help and suggestions during the development of `QDECR`. The authors would like to additionally thank the following people (in alphabetic order): Hieab Adams, Elisabet Blok, Koen Bolhuis, Manon Hilligers.