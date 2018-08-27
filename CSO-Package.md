### Get started
Hi! This package provides a convenient means of importing CSO data tables which are stored on Statbank. To install, use the following (requires devtools):  
`devtools::install_github("brendanjodowd/CSO")`  

### Get Data
Use the function `get_cso()` to import data tables, where the argument is the 5 character code for the data table. To import monthly unemployment data, for example, use:  
`unemployment.data <- get_cso("MUM01")`  

### Find Tables
To help you find relevant data, the package also contains a dataframe called '`statbank`' which contains titles and table codes for all of the data tables held on Statbank. So, to find data tables containing information on unemployment, for example, you could use:  
`unemp.tables <- statbank[grepl("unemployment" , statbank$Title , ignore.case = TRUE),]`

