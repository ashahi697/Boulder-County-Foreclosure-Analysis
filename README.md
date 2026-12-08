# Boulder-County-Foreclosure-Analysis

Analyzing residential foreclosure sale prices compared to county-assessed property values.

## Project Overview

For this project, I wanted to look at the relationship between residential foreclosure sale prices and county-assessed property values in Boulder County. I also wanted to see how property prices and transaction volumes varied across different cities within the county and how the housing market has changed over time.

## Research Question

How much higher or lower are residential foreclosure properties sold for in comparison to their assessed values by the county? I also want to see how much this varies across different cities within Boulder County, primarily Boulder, Longmont, and Lafayette.

## Data Sources

I obtained my data from the Boulder County Assessor's Office. Since the county makes this information publicly accessible, I was able to download the CSV files directly rather than having to scrape the entire website.

The three main datasets I used were:

- `Sales.csv` – Property sale prices, transaction dates, and deed information.
- `Values.csv` – Property values assessed by Boulder County.
- `Owner_Address.csv` – Property ownership and address information.

I also explored Zillow as a potential additional data source to help differentiate foreclosure properties from traditional residential property sales.

## Methodology

I primarily used Python for this project, leveraging libraries such as Pandas, NumPy, BeautifulSoup, Requests, and Matplotlib.

I started by looking into whether the data could be scraped from the Boulder County website. After realizing that the county already makes this data accessible through downloadable CSV files, I downloaded the three datasets, placed them in the same folder, and started working in Jupyter Notebook.

I used Pandas to do a large portion of the data cleaning, making sure the columns were consistent and that there were no unnecessary duplicates or inconsistencies in the data. From there, I worked on bringing the datasets together so I could compare property sales, assessed values, and property locations.

For my initial analysis, I looked at the number of sales, average sale prices, and median sale prices for each year. I then grouped these transactions by city to better understand how location plays a role in property pricing.

## Findings

I chose to look at the years 2019, 2020, and 2026 because I wanted to compare the housing market before, during, and after the COVID-19 pandemic to see if there were any interesting trends.

I primarily focused on transaction volumes and median sale prices across Boulder, Longmont, and Lafayette.

From my initial analysis, I found that location plays a large role in property pricing within Boulder County. Even though these cities are located within the same county, there are differences in their housing markets.

One issue I ran into was that my initial analysis gave me a better understanding of general property sales rather than foreclosure sales specifically. I was unable to reliably differentiate between foreclosure transactions and traditional residential property sales using my initial approach.

This is where Professor Keegan's feedback came into play. I began looking into additional data sources, such as Zillow, to see whether foreclosure properties could be identified more accurately.

## Limitations

One of the biggest limitations of this project was identifying which property transactions were actually foreclosures. Although Boulder County provides a large amount of publicly accessible data, differentiating between different types of property sales was more difficult than I initially anticipated.

Another limitation is that county-assessed property values do not necessarily reflect the current market value of a property at the time it is sold.

The data for 2026 may also not represent a complete year, which is something to consider when comparing transaction volumes across the three years.

## Running the Project

All of my analysis was conducted through Jupyter Notebook using Python. The three CSV files should be placed in the same directory as the notebook. Running the notebook from top to bottom will reproduce the data cleaning, analysis, and visualizations.

## Conclusion

The goal of this project was to gain a better understanding of the relationship between property sale prices and county-assessed property values while also looking at how location and changes in the housing market play a role.

Although identifying foreclosure transactions presented some challenges, this project allowed me to gain more experience working with publicly available datasets, cleaning and combining large amounts of data, and using Python to analyze real-world housing market trends.
