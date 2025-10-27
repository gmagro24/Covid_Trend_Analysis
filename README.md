# Covid-19 Trends Analysis 

## Overview
This projet ana;yzes reported COVID-19 data from 2020 to explore trends in testing, positive cases, and deaths. 
Two seperate analysis are being conducted; one at the global level, one focusing on the United States. 

## Dataset 
- Source: [COVID-19 Worldwide Testing Data by sloth (Kaggle)](https://www.kaggle.com/sloth/covid19-worldwide-testing-data)
- Coverage: Global, 2020
- Key Variables:
    - `Date`: Date of record (YYYY-MM-DD)
  - `Country_Region`: Country name
  - `Province_State`: State or province
  - `positive`: Cumulative positive cases
  - `death`: Cumulative deaths
  - `total-tested`: Cumulative tests
  - `daily_positive`: Daily positive cases
  - `daily_tested`: Daily tests conducted
 
## Project Structure 
COVID19_trends/  
├─ covid19.csv  
├─COVID19_GlobalTrends.rmd   
├─COVID19_usTrends.rmd  
├─README.md   
└─COVID19_Trends.Rproj  

## How to Run 
1. Clone the project from github
```bash 
git clone https://github.com/gmagro24/Covid_Trend_Analysis.git
```
2. Open `COVID19_trends.Rproj` in Rstudio.  
3. Install the required packages: 
```r
install.packages(c("dplyr", "ggplot2", "lubridate", "reshape2", "ggrepl", "tidyr"))
```
4. Run the analysis scripts and read analysis 

## Contact 
Author: Gina Magro  
Email: magro.g@northeastern.edu
GitHub: https://github.com/gmagro24/
