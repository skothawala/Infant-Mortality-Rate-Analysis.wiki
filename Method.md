#### Method
First I downloaded the data from the [Chicago Data Portal](https://data.cityofchicago.org/). Specifically, I downloaded the following csv files:
* [Census Data - Selected socioeconomic indicators in Chicago, 2008](https://data.cityofchicago.org/Health-Human-Services/Census-Data-Selected-socioeconomic-indicators-in-C/kn9c-c2s2)
* [Public Health Statistics- Infant mortality in Chicago, 2005– 2009](https://data.cityofchicago.org/Health-Human-Services/Public-Health-Statistics-Infant-mortality-in-Chica/bfhr-4ckq)
* [Public Health Statistics - Prenatal care in Chicago, by year, 1999 – 2009](https://data.cityofchicago.org/Health-Human-Services/Public-Health-Statistics-Prenatal-care-in-Chicago-/2q9j-hh6g)

My next step was to parse and load the data into the python analysis file. I did this using python's csv package. The great thing about these csv files is that they are presented in a similar fashion. Basically, each line represents the statistics for each one of the 77 neighborhoods in Chicago. The ordering of the lines is similar in all three files (e.g. line 2 in all three files corresponds to statistics for the Rogers Park Neighborhood, line 3 for West Ridge etc). Because of this I was able to load statistics for the infant mortality, prenatal care and the socioeconomic factors into an array where the indexes aligned--meaning that index 0 in all three arrays referred to Rogers Park, index 1 to West Ridge etc.

After loading the data, I was easily able to use [Scipy's](http://www.scipy.org/) pearsonr method to calculate the correlation between the different factors.
