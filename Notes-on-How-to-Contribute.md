### Notes About How to Contribute

To begin please fork the icd project, and clone it to your local machine.

You can develop on your local and then push your commit to the remote fork.  

The project uses Continuous Integration, so when your work is pushed you'll get automatic alert if it passed the builds or needs adjustment. Check the log-files for clues.

Once CI tests are successful a pull-request can be made for review / discussion, and someone will merge it to the main project.

#### Some Steps Before Pushing Commits

1. Document with devtools::document
2. R Build 
3. R Check 
4. R Test 
5. Delint (see delint section).

Steps 2-3 can be performed in RStudio, or devtools at the command line.

##### Documenting functions, NAMESPACE, DESCRIPTION

If you follow the commenting convention of Roxygen2 then devtools::document will help generate the documentation, and export functions to the NAMESPACE file.  

You may use devtools::document before pushing to remote to pass checks on documentation.

##### Use of External Packages

You may want to ensure packages used in your code have appropriate entries in DESCRIPTION and NAMESPACE files.

dplyr - is a highly popular package that creates optimized functional verbs like 'filter', 'group_by', 'left_join', on data.frames or data.tables.  The issue here is variables via Non-Standard Evaluation w.r.t. to R check package, and Travis & Wercker.  A suggestion is to use standard-evaluation where possible, and then the globalVariables workaround:
http://www.r-bloggers.com/non-standard-evaluation-and-standard-evaluation-in-dplyr/

##### Unit Tests
Unit-tests will have to pass in Travis & Wercker for the merge/pull requests to be successful, soUnit tests should be pushed with working code.  Therefore, if you like the 'test-first' coding style you may weigh the number of tests you write at a time with 'integrating often'.

##### Delinting with: RStudio, formatR, devtools::lint 
There are a couple ways to pass de-linting in Travis & Wercker CI builds.

See: https://github.com/jackwasey/icd/pull/87

A first stab at delinting can be done via RStudio - 'Code' -> 'Reformat 'Code' (ctrl-shift-A)
Then the package devtools::lint (or the package lintr) can be used. This is the same lint check used in Travis / Werker.

The package formatR is handy tool, it can format a directory, whatever is in your clipboard or via its shiny app UI. It can replace = with <-, although it can have trouble with magrittr. 

##### Use of RStudio Build Functionality

1. Build & Reload
2. Check
3. Test 
