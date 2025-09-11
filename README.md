# Cleaning the Weather Forecast … more

The National Weather Service provides an hour-by-hour forecast for the
next seven days at the website `forecast.weather.gov`.

The file `scraper.R` contains the function `get_forecast_wide` which
downloads hourly forecast for the specified location, and converts the
xml format into an R data frame.

    source("scraper.R", verbose=F)

    head(get_forecast_wide)

    ##                                                                                                      
    ## 1 function (latitude, longitude)                                                                     
    ## 2 {                                                                                                  
    ## 3     url <- sprintf("https://forecast.weather.gov/MapClick.php?lat=%f&lon=%f&FcstType=digitalDWML", 
    ## 4         latitude, longitude)                                                                       
    ## 5     xml_data <- read_xml(url)                                                                      
    ## 6     write_xml(xml_data, file = "download.xml")

The `get_forecast_wide` function can be used to get data for Lincoln, NE
or Ames, IA as shown below. Note that this code chunk is set to not
automatically evaluate `eval = FALSE`, since we do not want to download
new data every single time we render the current document. Instead, the
results are saved in `rds` format and loaded in the next code chunk.

    lincoln <- get_forecast_wide(40.8164, -96.6882)

    saveRDS(lincoln, "lincoln.rds")

    ames <- get_forecast_wide(42.04, -93.68)
    saveRDS(ames, "ames.rds")

Load previously saved data for Lincoln:

    lincoln <- readRDS("lincoln.rds")
    head(lincoln)

    ## # A tibble: 6 × 15
    ##   times         temperature_hourly temperature_dew poin…¹ temperature_heat ind…²
    ##   <chr>         <chr>              <chr>                  <chr>                 
    ## 1 2025-09-10T2… 71                 65                     ""                    
    ## 2 2025-09-11T0… 69                 64                     ""                    
    ## 3 2025-09-11T0… 67                 64                     ""                    
    ## 4 2025-09-11T0… 67                 63                     ""                    
    ## 5 2025-09-11T0… 66                 63                     ""                    
    ## 6 2025-09-11T0… 65                 62                     ""                    
    ## # ℹ abbreviated names: ¹​`temperature_dew point`, ²​`temperature_heat index`
    ## # ℹ 11 more variables: `probability-of-precipitation_floating` <chr>,
    ## #   `wind-speed_sustained` <chr>, `wind-speed_gust` <chr>,
    ## #   direction_wind <chr>, `cloud-amount_total` <chr>, humidity_relative <chr>,
    ## #   `hourly-qpf_floating` <chr>, latitude <chr>, longitude <chr>,
    ## #   conditions <chr>, source <chr>

# TODO

Your job is to ensure correct data formats and write rules for checking
data.

1.  Create a Quarto document called `index.qmd`, add it to the
    repository and include all of your answers and code in that file.
    Make sure to structure it such that it is obvious, which question
    you are addressing in which section of the file.

2.  For a place of your choice in the US use the function
    `get_forecast_wide` to get the 7-day forecast for that location.
    Save the data you scraped in an `rds` file and add the file to the
    homework repo.

3.  Use functionality from the `testdat` package to show that the
    variables `latitude, longitude,` and `times` are a key for the data
    set.

4.  The function `get_forecast_wide` returns character variables only.
    Change the type of each variable to the most appropriate format to
    analyse the data. In case of ambiguity, the variable names contain
    the unit in brackets.

5.  Write a set of at least three *different* checks of hard constraints
    on ranges (checking that percentages are between 0 and 100 counts
    for one check, regardless of how many of the variables are reported
    in percentages).

6.  Write a set of at least three different checks of plausible
    constraints on ranges.

7.  Explore some of the relationships and create one conditional check
    involving at least two variables.

## Submission

Make sure that your file `index.qmd` includes all details to make your
answers fully reproducible. Ensure that the file renders properly. Add
all relevant(!) files to the repository, commit, and push!
