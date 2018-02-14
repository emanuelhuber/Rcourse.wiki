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


# R task views... I don't see "hydrogeology"?!
![R Cran task view](https://github.com/emanuelhuber/Rcourse/blob/gh-pages/imgPres/rcran-task-view.png)


# Potential use of R for AUG group
**Nice tools**

![workflow](https://github.com/emanuelhuber/Rcourse/blob/gh-pages/imgPres/workflow.png)
 
-> from the raw data to report/publication figure through data analysis/processing

# Analysis/processing/modelling

* data analysis
    - statistics
    - linear regression
    - boxplot
    - linear regression (p-value, R^2)
    - PCA (linear relationship)
    - cluster analysis
    - dendogram
* time-series analysis + interpolation + visualisation
    - Example: NF-Fisch, CD-Experiment
    - Gaussian process (`GauProMod`)
* R is a GIS software (sp, rgeos, raster, rgdal)
    - download tiles webgis of Italy region
* Subsurface heterogeneity model
    - Gaussian process (`RandomFields`)
    - `CBRDM`
* RRAWFLOW: Rainfall-Response Aquifer and Watershed Flow Model 
* Modflow > stochastic simulations
    - Example: subsurface flow mixing (based on code from [https://github.com/USGS-R/wrv](https://github.com/USGS-R/wrv)
    - physically based lumped model to simulate groundwater fluctuations in response to precipitation and pumping: [package ambhasGW](https://cran.r-project.org/package=ambhasGW)  [Sekhar et al. (2017)](www.mdpi.com/2071-1050/10/1/26/pdf)
* GPR processing
    - Example: RGPR
* Database 
    - extract and visualise data
    - quality control > detect "outliers", bad quality data, errors
    - text analysis
* Misc
    - spatial point process

> Understand what you are doing!

# Reporting

* publication-quality figures (see also package `ggplot2`)
* Report/presentation/book: HTML/PDF (packages `RMarkdown` and `knitr`)
* interactive web apps (package `shiny`)
* R package (code and/or data)

# A great tool to maintain your code: github
## github <img src="https://github.com/emanuelhuber/Rcourse/blob/gh-pages/imgPres/input/github-logo.png" height="32"/>
> Facebook for geeks. Instead of uploading videos of your cat, you upload software.

– *Wired Magazine*

> a web-based hosting service for version control using git

## git <img src="https://github.com/emanuelhuber/Rcourse/blob/gh-pages/imgPres/input/git-logo.png" height="32"/>
> a free and open source distributed version control system

![github2](https://github.com/emanuelhuber/Rcourse/blob/gh-pages/imgPres/input/distributed-vc.png)

- public/private repository
- version control
- project website
- fork, clone, pull request, merge request
    