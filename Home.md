## To do
* Make an error message when a non-legitimate table code is passed to get_cso.
* In help file for get_cso, change reference from table_name to table.code. 
* Change name of cso_database to statbank.
* Change column heading "short.code" to "table.code". 
* Think about getting rid of unnecessary files that are committed.
* Update Description file. It is accessed using `packageDescription("CSO")`
* Work on package requirements. What happens when someone doesn't have rjstat? Does `require()` work? Should I use the following (`require `invisibly returns T/F)? 

`if (!require(package)) install.packages('package')`

`library(package)`

Check http://kbroman.org/pkg_primer/pages/depends.html