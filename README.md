# Temporal and Vertical Patterns in Microbial ATP at Station ALOHA

** Please read the SETUP.txt file before downloading and running code, may need to run using jupyter lab **

This project examines how microbial ATP concentrations vary vertically and temporally at Station ALOHA using the Hawaii Ocean Time series (HOT) data collection program. CTD pressure is used as a vertical measurement for depth, assuming 1 decibar is approximately 1 meter in depth. The ocean depth profiles are binned into five zone depths and statistically analyzed for significance between depth zones and ATP values. In addition, ATP data was binned into months and seasons to test statistical differences. Lastly, this project looks into particulate carbon, phaeopigments, and dissolved oxygen with their relationship with ATP.

### Data source

Data were accessed through HOT-webODV
Mieruch, S. \& Schlitzer, R., HOT-webODV, https://hot.webodv.awi.de , 2026.
https://hot.webodv.awi.de/data



U.S. Census Bureau. (2026, May). Feature catalog for the 2025 state and equivalent entities for United States cartographic boundary file (Version 2026-05) \[Data set]. U.S. Department of Commerce. https://www.census.gov/geographies/mapping-files/time-series/geo/cartographic-boundary.html



HOT\_ATP\_Project/DATA/map/ne\_10m\_ocean.README.html



#### Data locations

HOT data path: HOT\_ATP\_Project\\DATA\\HOT\\ATP\_depth\_HOT\_webODV.csv

Mapping data path: HOT\_ATP\_Project\\DATA\\map



### Project files

The data analysis is located in: HOT\_ATP\_Project\\CODE\\final\_atp\_project\_code\_Buczek.ipynb

