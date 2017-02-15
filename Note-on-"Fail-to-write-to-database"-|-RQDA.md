This issue is caused by RSQLite update, since RQSLite 1.1.0 slightly changes some APIs.

If you use RQDA 0.2-7 or 0.2-8, please downgrade RSQLite to 1.0.0.

If you need to use RQSLite 1.1.0, you can install the development version of RQDA from github.


### Examples
**Xubuntu 16.10 / RStudio 1.0.136  / RQDA 0.2-8**

devtools did not work. The downgrade to RSQLite was successful (enter into the RStudio GUI / command line):
`install.packages('https://cran.r-project.org/src/contrib/Archive/RSQLite/RSQLite_1.0.0.tar.gz', repos=NULL, type="source")`