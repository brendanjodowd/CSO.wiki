## To Do
* Modify `get_cso` so that it identifies "Month" "Year" and "Quarter" variables, and converts these into some numeric format, or provides a numeric alternative. - NOTE: I would have to decide on a policy for choosing a date within each month/quarter. README covers use of parse_date_time for simple conversion.  
* Have a reasonably good NI outline. Need to remove State from `counties` and `admin_counties` and add NI.  Then produce at least one good vignette.    
* Add `theme_cso_maps()` function, including documentation. See info [here](https://stackoverflow.com/questions/29536904/saving-own-ggplot-theme-in-package-and-document-it) and [here](https://community.rstudio.com/t/adding-ggplot-themes-and-color-palettes-to-a-package/2418).
* Other regions to include as maps:
    * Province
    * Regional Veterinary Offices
    * Region Visited (similar to NUTS)
    * All 32 counties, as in EDA03



## Useful Code  
Note you can check installed packages using `installed.packages()`.  
You can remove packages using `remove.packages("some_package")`. This will allow me to test dependency of rjstat, for example. 

Other useful functions:  
`old.packages()` - Tells you what needs updating.  
`update.packages()` - Updates all packages. Or use specific package name.  
`detach("some_package", unload=TRUE)` - Detaches the package from your environment, but doesn't uninstall it.  

## Old Dev Notes  
* Add NI outline (DONE, sort of)  
* Find County outlines (DONE)  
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

