This project was part of the course "Geospatial Databases" in the winter term of 2016/2017 at the Free University of Berlin. It aims to inspect the [18th Berlin state election](https://en.wikipedia.org/wiki/Berlin_state_election,_2016) in terms of Gerrymandering.

[[https://github.com/pawod/gerrymandering/blob/master/screenshot.png|alt=octocat]]

To display the LaTEX formulas contained in this wiki, you may use [this chrome extension]( https://chrome.google.com/webstore/detail/github-with-mathjax/ioemnmodlmafdkllaclgeombjnmnbima).

# Features

**1. Calculation of a *gerry-score* using various metrics for [compactness](https://github.com/pawod/gerrymandering/wiki/Gerrymandering-Indicators)**

- visualization of election results
- visualization of gerry-score by district
- visualization of total gerry-score (all districts)
- color districts on map by gerry-score (green to red & blue to yellow for color blind users)

**2. Redistriction (TODO)**

- reshape districts such that gerry-score is reduced
- reshape districts such that a selected party wins or gets more influence


# TODOs

- are there any [specifics of german election law](https://github.com/pawod/gerrymandering/wiki/German-Election-Law) to be considered for the analysis?

# Technical Details

- Python 3.5 driven backend running [Flask](http://flask.pocoo.org/)
- [Carto](https://carto.com/) for managing the shape files
- [Leaflet](http://leafletjs.com/) for map visualization
- [Google Charts](https://developers.google.com/chart/) for visualization of statistics
- [Twitter Boostrap](http://getbootstrap.com/) based UI style