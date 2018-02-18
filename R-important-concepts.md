
Note <-, the directional “arrow” assignment symbol which creates a new object and assigns it to the value you have given.


If you require help on any function, use the help command, e.g. help(plot). Because R users love being concise, this can also be written as ?plot. Feel free to use it at any point you would like more detail on a specific function (although R’s help files are famously cryptic for the un-initiated). Help on more general terms can be found using the ?? symbol. To test this, try typing ??regression.

[check](https://swcarpentry.github.io/r-novice-inflammation/13-supp-data-structures/)

# Object types
![object types](https://github.com/emanuelhuber/Rcourse/blob/gh-pages/imgPres/object_types.png)

* numeric, matrix, list, data.frame
* S3 and S4 classes [tutorial](http://mazamascience.com/Classes/IRIS_2015/Lesson_06_WorkingWithSeismicTraces.html)
    * date and time 
        [good tutorial](http://biostat.mc.vanderbilt.edu/wiki/pub/Main/ColeBeck/datestimes.pdf)
    * spatial data

# Functions to understand your data
* `class()`
* `unclass()`
* `typeof()`
* `str()`
* `class()`
* `name()`
* `dim()`, `length()`
* S4
    - `isS4()`, `getSlots()`, `slotNames()`
* attributes()

# Namespace
`packageName::functionName()`



- R language
    - Most important:
        - help() and '?' str() typeof() class()
        - google: "R Cran plot surface 3D", 
                  "how to extract rows and columns of a data frame"
    - document R to Matlab!
    - Basic object types
        - data.frame
        - date and time
        - spatial data
    - S3 and S4 classes
    - source()
    - plot functions
        - plot3D
    - read/write


   
- Output
    - save figures
    - save data -> txt, rds