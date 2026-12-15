Title: Introducing ClimatePatterns.app
Date: 2026-08-13
Category: Blog
Tags: Climate Change, Data Visualization, ClimatePatterns, Artificial Intelligence
Author: Akshay Lal
Summary: <p>In 2024, I <a href="/san-francisco-bay-area-global-warming-trends.html">analyzed historical temperature data from San Francisco International Airport</a> to understand how the local climate had changed over several decades. I wanted to expand this analysis to other locations across the United States and make the data accessible through an interactive web application. During the summer of 2026, I began developing ClimatePatterns.app.</p><p><img src="/images/climatepatterns-app/climatepatterns-main-page.png" alt="ClimatePatterns.app homepage"></p><p><em>ClimatePatterns.app homepage showing long-term temperature changes across U.S. locations. Larger circles indicate greater changes, while arrows indicate the direction of change.</em></p>

In 2024, I [analyzed historical temperature data from San Francisco
International Airport]({filename}sfo-global-warming.md) to understand how the local climate had changed
over several decades. I wanted to expand this analysis to other locations
across the United States and make the data accessible through an interactive
web application. During the summer of 2026, I began developing
[ClimatePatterns.app](https://climatepatterns.app).

The goal of ClimatePatterns.app is to help people understand how temperature,
rainfall and air quality have changed in their local communities. Although
climate change is often discussed in terms of global trends, examining local
data makes it possible to explore how environmental conditions have changed
in places where people live.

![ClimatePatterns.app homepage]({static}/images/climatepatterns-app/climatepatterns-main-page.png)

*ClimatePatterns.app homepage showing long-term temperature changes across
U.S. locations. Larger circles indicate greater changes, while arrows
indicate the direction of change.*

The application currently provides historical data for 42 locations across
the United States, using temperature and precipitation data from the National
Oceanic and Atmospheric Administration (NOAA) and air quality data from the
Environmental Protection Agency (EPA).

The interactive map allows users to compare changes in temperature, rainfall,
fine-particle pollution (PM2.5) and ground-level ozone across different
locations. Selecting a location opens a detailed view where users can explore
historical trends, adjust the date range, select individual seasons and
aggregate data by month, year or decade.

![Temperature trends at San Francisco International Airport]({static}/images/climatepatterns-app/climatepatterns-sfo-page.png)

*Annual maximum and minimum temperature trends at San Francisco International
Airport from 1946 to 2025, with AI-generated insights and highlighted data points.*

One interesting pattern in the San Francisco data is that minimum temperatures
have been increasing faster than maximum temperatures. Between 1946 and 2025,
the fitted minimum-temperature trend is approximately 0.62°F per decade,
compared with 0.34°F per decade for maximum temperatures.

The application allows users to explore whether similar patterns are present
in other locations and how these patterns vary across different seasons.

ClimatePatterns.app also allows users to explore two major air pollutants:
fine particulate matter (PM2.5) and ground-level ozone.

PM2.5 consists of airborne particles with diameters of 2.5 micrometers or
less. These particles can penetrate deep into the lungs and cause health
problems. In San Francisco, average fine-particle pollution declined from
12.3 µg/m³ in 1999–2008 to 8.2 µg/m³ in 2015–2024, with a long-term
decline of approximately 2.9 µg/m³ per decade.

![Fine-particle pollution trends in San Francisco]({static}/images/climatepatterns-app/climatepatterns-sfo-fine-particles-page.png)

*Annual average fine-particle pollution in San Francisco from 1999 to 2024,
showing a long-term decline.*

Ground-level ozone is an air pollutant formed when other pollutants react
in sunlight. Unlike the ozone layer in the upper atmosphere, ground-level
ozone can harm respiratory health. In contrast to fine-particle pollution,
the annual average of daily maximum ozone concentrations in San Francisco
shows an increasing trend of approximately 2.5 parts per billion (ppb)
per decade from 1986 to 2024.

![Ground-level ozone trends in San Francisco]({static}/images/climatepatterns-app/climatepatterns-sfo-ground-level-ozone-page.png)

*Annual average daily maximum ground-level ozone concentrations in San
Francisco from 1986 to 2024, showing a long-term increase.*

These contrasting trends illustrate how air quality can improve for one
pollutant while worsening for another.

I also integrated AI into the application to make historical climate data
easier to interpret. The application computes statistics from the selected
data and uses a language model to generate a summary of the observed trends.
Users can also ask questions about specific years, unusual observations or
long-term changes. Relevant data points can be highlighted on the chart to
help users connect the AI-generated explanations with the underlying data.

## Design and implementation

![climatepatterns-design.png](images/climatepatterns-app/climatepatterns-design.png)

I built ClimatePatterns.app in Python, using Streamlit for the web interface, Pandas for data processing and analysis, and Plotly for interactive charts. A configuration file identifies the weather station and air quality monitoring site associated with each of the app’s 42 locations. For each location, I preferred weather and air quality monitoring sites that had been operating the longest and tried to choose sites close to each other.

Data preparation is done before the application runs. Scripts download temperature and precipitation records from NOAA and air quality records from the EPA’s Air Quality System (AQS). They then organize the observations by date, remove duplicate NOAA records and resolve overlapping EPA monitor records. For each location, this process produces four files: temperature, precipitation, fine-particle pollution and ground-level ozone. Each file contains years of historical observations, with one row per recorded date. The application loads these files to power its interactive location dashboards.

The homepage map shows how temperature, rainfall and air quality have changed across the app’s 42 locations. Larger circles indicate greater changes, while arrows show whether values have increased or decreased. Short descriptions summarize the changes at each location. To prepare this information, a second preprocessing step reads the preprocessed CSV files and calculates annual average temperatures, annual precipitation totals and annual average pollutant concentrations. It analyzes the available historical data to show whether each location has become warmer or cooler, wetter or drier, and whether its air quality has improved or worsened. The resulting change values and descriptions are saved in a JSON file that the application loads to display the map.

During the second preprocessing step, the analysis also identifies notable patterns, such as long-term warming, stronger warming during a particular season, or contrasting changes in fine-particle pollution and ground-level ozone. These findings are ranked, turned into short descriptions using sentence templates, and saved for the application to display as insight cards below the map. Selecting a card opens the relevant location dashboard with the corresponding pollutant or season selected.

When a user opens a location dashboard, the application loads the historical data files generated during the first preprocessing step into Pandas DataFrames. It filters the data according to the page controls, such as date range and season, then aggregates the observations for the selected view. For example, the annual temperature view shows the average daily maximum and minimum temperatures for each year. Annual rainfall shows yearly precipitation totals, while annual air quality views show yearly average pollutant concentrations. AQI values are also used to count days above the application’s unhealthy-air threshold. This aggregated data feeds the Plotly charts and dashboard calculations. A linear trend line is also created and displayed in the charts. Streamlit caches the loaded files so changing a control does not require repeatedly reading the same data from disk.

The AI Insights box above each chart summarizes the selected data in plain language and lets users ask questions. To generate these insights, a statistics module analyzes the selected chart data, calculating averages, identifying the highest and lowest periods, measuring trends and their statistical significance, and comparing earlier and later periods where enough data are available. For temperature, it also examines maximum and minimum temperatures separately.

The application summarizes these statistics for the selected location and date range and sends them to OpenAI’s GPT-5 mini model with instructions to explain the supplied results without calculating new statistics or inferring causes. This helps reduce model processing time and cost while lowering the risk of hallucinations. The model returns an explanation and a list of the dates or time periods it refers to. The application displays the explanation in the AI Insights box and highlights the corresponding points on the chart.

