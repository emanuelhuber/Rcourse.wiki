# R packages
Here example of a package documentation page: `https://cran.r-project.org/web/packages/sp/index.html`

![Doc00](https://github.com/emanuelhuber/Rcourse/blob/gh-pages/imgPres/documentation_00.png)
![Doc01](https://github.com/emanuelhuber/Rcourse/blob/gh-pages/imgPres/documentation_01.png)
![Doc02](https://github.com/emanuelhuber/Rcourse/blob/gh-pages/imgPres/documentation_02.png)
![Doc03](https://github.com/emanuelhuber/Rcourse/blob/gh-pages/imgPres/documentation_03.png)
![Doc04](https://github.com/emanuelhuber/Rcourse/blob/gh-pages/imgPres/documentation_04.png)

## Getting help
* get help on the function `plot()`: 
    ```r
    help(plot)
    ```
    or 
    ```r
    ?plot
    ```
* get help on general terms
    ```r
    ??regression
    ```
* ?? `library(help = "base")`
See [getting help with R](https://www.r-project.org/help.html)

# R language
[Official documentation](https://cran.r-project.org/doc/manuals/r-devel/R-lang.html)

## Main differences to MATLAB

* `x <- x + 10` instead of `x = x + 10`
* Matrices A: `A[1, 3]` instead of `A(1, 3)`
* comments with `#` instead of `%`
* R is more structured: use `{` in the loop
    ```r
    for(i in 1:10){
      # my code here
    }
    ```
[Matlab - R](https://cran-r.c3sl.ufpr.br/doc/contrib/Hiebeler-matlabR.pdf)




## Object types
[check](https://swcarpentry.github.io/r-novice-inflammation/13-supp-data-structures/)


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

`methods(class = "sf")`

# Namespace
`packageName::functionName()`

# pipe
`%>%`

```r
third(second(first(x)))
first(x) %>% second %>% third
```
[source](https://bookdown.org/rdpeng/exdata/managing-data-frames-with-the-dplyr-package.html#section)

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