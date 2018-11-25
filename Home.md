# About

This project was part of the course "Geospatial Databases" in the winter term of 2016/2017 at the Free University of Berlin. It aims to inspect the [18th Berlin state election](https://en.wikipedia.org/wiki/Berlin_state_election,_2016) in terms of Gerrymandering.

[[https://github.com/pawod/gerrymandering/blob/master/screenshot.png|alt=octocat]]

To display the LaTEX formulas contained in this wiki, you may use [this chrome extension]( https://chrome.google.com/webstore/detail/github-with-mathjax/ioemnmodlmafdkllaclgeombjnmnbima).

# Features

**1. Calculation of a *gerry-score* using various metrics for [compactness](https://github.com/pawod/gerrymandering/wiki/Gerrymandering-Indicators)**

- Calculation of gerry-score by district (Wahlkreis)
- Coloring districts on map by gerry-score

**2. Simple Analysis of Election Results**
- Visualization of overall election results per party
- Visualization of election results for each party per district on map

# Open Tasks
- Election Analysis
  - Comparison of district shapes in different elections and analysis of their influence on results
- Redistriction
  - Prevention of Gerrymandering: Reshaping districts such that gerry-score is reduced
  - Active Gerrymandering: Reshaping districts such that a selected party wins or gains more influence
  - See [this wiki page](https://github.com/pawod/gerrymandering/wiki/Gerrymandering-Methods) for an overview on common methods

- [German election law](https://github.com/pawod/gerrymandering/wiki/German-Election-Law)
  - What specifics have to be considered for the analysis of berlin state elections in terms of Gerrymandering?
  - Is Gerrymandering possible at all or are the effects of redistricting mitigated by German election law?

# Technical Details

- Python 3.5 driven backend running [Flask](http://flask.pocoo.org/)
- [Carto](https://carto.com/) for managing the shape files
- [Leaflet](http://leafletjs.com/) for map visualization
- [Google Charts](https://developers.google.com/chart/) for visualization of statistics
- [Twitter Boostrap](http://getbootstrap.com/) based UI style