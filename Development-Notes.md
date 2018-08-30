## To Do
* Modify `get_cso `so that it identifies "Month" "Year" and "Quarter" variables, and converts these into some numeric format, or provides a numeric alternative.
* Maybe include shapefiles for producing maps of Census data, or supply a vignette using shapefiles.

### On Maps  
* Add NI outline  
* Find County outlines (as opposed to admin county outlines)

## Useful Code  
Note you can check installed packages using `installed.packages()`.  
You can remove packages using `remove.packages("some_package")`. This will allow me to test dependency of rjstat, for example. 

Other useful functions:  
`old.packages()` - Tells you what needs updating.  
`update.packages()` - Updates all packages. Or use specific package name.  
`detach("some_package", unload=TRUE)` - Detaches the package from your environment, but doesn't uninstall it.  

## Old Dev Notes
* Make an error message when a non-legitimate table code is passed to get_cso. DONE
* In help file for get_cso, change reference from table_name to table.code. DONE
* Change name of cso_database to statbank. DONE
* Change column heading "short.code" to "table.code". DONE
* Think about getting rid of unnecessary files that are committed.
* Update Description file. It is accessed using `packageDescription("CSO")`. OK
* Work on package requirements. What happens when someone doesn't have rjstat? Does `require()` work? Should I use the following (`require `invisibly returns T/F)?  

`if (!require(package)) install.packages('package')`  
`library(package)`  

Check http://kbroman.org/pkg_primer/pages/depends.html  

