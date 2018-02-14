# R - recent trend
R is ranked in 2017 as the sixth top programming language by the IEEE (Institute of Electrical and Electronics Engineers)

![R sixth top programming language](https://spectrum.ieee.org/image/MjkyNzIzNQ.jpeg)

# Why R is so popular
* free and open-source
* runs on Linux, Windows and MacOS.
* large community
* many packages available that are documented
* can link C, C++, Fortran code
* great for data analysis (Google, Airbnb, Facebook, Microsoft...)
* high-quality graphics

# Incredible R Data import/export

![R data import/export](https://github.com/emanuelhuber/Rcourse/blob/gh-pages/imgPres/input.png)


# R Environment
## Gui and packages
> More than 12'000 packages!
![Package](https://github.com/emanuelhuber/Rcourse/blob/gh-pages/imgPres/packages.png)

## packages -> structure & installation

![package structure](https://github.com/emanuelhuber/Rcourse/blob/gh-pages/imgPres/input/package_structure.jpg)


# R task views
![R Cran task view](https://github.com/emanuelhuber/Rcourse/blob/gh-pages/imgPres/rcran-task-view.png)
**'hydrogeology' is not a task view**

Next: potential use of R for AUG group
 
* Nice tools
    * data tidying/cleaning 
    * data analysis
    * data processing
    * modeling/simulation
    * reporting 
* reporting (nice figures, reports, packages publication for code and data)
* ++reproducible workflow++ 

   -> from the raw data to report/publication figure through data analysis/processing





- R overview
    - statistics
    - geostatistics (RandomFields 2D and 3D, )
    - signal processing
    - spatial point process
    
- R for AUG
    - Reproducible research/workflow 
      -> from the raw data to report/publication figure through data analysis/processing
      -> Konkrete Beispiele folgen
    - Applications
        - data analysis
          -> statistics
          -> time-series analysis + interpolation + visualisation
          Example: NF-Fisch, CD-Experiment
        - GIS analysis (sp, rgeos, raster, rgdal)
          -> application: download tiles webgis of Italy region
        - Modflow > stochastic simulations
          Example: subsurface flow mixing
        - GPR processing
          Example: RGPR
        - Database 
          -> extract and visualise data
          -> quality control > detect "outliers", bad quality data, errors
          -> text analysis
    - Reporting: 
      - RMarkdown / knitr
      - shiny app
      - publication-quality figures
      Example: this presentation
    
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


    
- Data Analysis (code/example + explanation on the method)
    - boxplot
    - linear regression (p-value, R^2)
    - PCA (linear relationship)
    - cluster analysis
    - time-series analysis
    
- Output
    - save figures
    - save data -> txt, rds
    
- reporting
    - RMarkdown / knitr etc.