Title: Building an Environmental Monitoring Boat
Date: 2026-11-29
Category: Blog
Tags: Environmental Monitoring, Water Quality, Foster City, ESP32, Data Visualization, Autonomous Navigation
Author: Akshay Lal
Summary: <p>Erckenbrack Park Beach in Foster City has repeatedly been ranked among the most polluted beaches in California due to elevated bacterial levels. I am exploring the development of an autonomous environmental monitoring boat to collect and map water quality measurements across Foster City Lagoon.</p><p><img src="/images/monitoring-boat/foster-city-lagoon.jpg" alt="Aerial view of Foster City Lagoon and Erckenbrack Park Beach"></p><p><em>Aerial view of Foster City Lagoon, with Erckenbrack Park Beach in the foreground.</em></p>

Erckenbrack Park Beach in Foster City is less than half a mile from my home.
Although the beach and the surrounding lagoon look relatively clean,
Erckenbrack Park has repeatedly been ranked among the most polluted beaches
in California due to elevated bacterial levels. In its
[2025–2026 Beach Report Card](https://healthebay.org/annual-beach-and-river-report-cards-2025-2026/),
Heal the Bay ranked the beach third on its Beach Bummers list, based on
bacterial pollution during summer dry weather. Droppings from Canada geese
have been identified as a contributing factor, as reported by the
[San Francisco Chronicle](https://www.sfchronicle.com/bayarea/article/Concerns-over-goose-poop-may-lead-this-Bay-Area-17179156.php)
and [ABC7 News](https://abc7news.com/post/foster-city-tackle-geese-poop-problem-scaring-away-birds-drones-lasers-dogs/17581744/).
This prompted me to explore the development of an autonomous environmental
monitoring boat to collect and map water quality measurements across Foster
City Lagoon.

![Aerial view of Foster City Lagoon and Erckenbrack Park Beach]({static}/images/monitoring-boat/foster-city-lagoon.jpg)

*Aerial view of Foster City Lagoon, with Erckenbrack Park Beach in the foreground.*

My interest in environmental issues began in elementary school when wildfire
smoke caused school closures and Foster City began raising its levees to
protect against rising sea levels. These experiences eventually led to my
analysis of historical climate data from the San Francisco Bay Area, which
in turn led to research in data sampling,
[scatterplot similarity]({filename}shapegrid-eurovis-2026.md) and human perception
of scatterplot similarity, as well as the development of
[ClimatePatterns.app]({filename}climatepatterns-app.md).

While my previous environmental work has involved analyzing and visualizing
publicly available data, this project will involve designing and building a
system to collect environmental data directly.

## Boat Design

I plan to use a commercially available GPS-enabled remote-controlled bait
boat as the base platform. An ESP32-S3 microcontroller will interface with
environmental sensors, a GPS receiver and a microSD card for onboard data
storage. A separate USB power bank will power the data collection system.

The initial version will use a waterproof DS18B20 temperature sensor to
record water temperature along with GPS coordinates and timestamps. I plan
to extend the system to measure other water quality parameters, including
pH, dissolved oxygen, electrical conductivity and turbidity.

Initially, the boat will be operated remotely while I test the data collection
system. Eventually, I would like the boat to navigate autonomously along
GPS-defined sampling routes. This will require investigating how to integrate
programmable navigation with the boat's existing motor control system.

## Water Quality Mapping

The collected measurements will be used to generate spatial visualizations
showing how water quality varies across different parts of the lagoon.

Although the proposed sensors cannot directly measure bacterial contamination,
it would be interesting to explore relationships between these environmental
measurements and bacterial levels obtained through laboratory testing.

I am also interested in exploring how a large water body can be characterized
using a relatively small number of strategically selected sampling locations
while minimizing the distance traveled by the boat. This connects to my earlier
research in data sampling, but in the context of collecting environmental
measurements rather than sampling an existing dataset.
