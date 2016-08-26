Additional data from the [Bureau of Labor Statistics](http://www.bls.gov/). 

[Instructions for importing the data are here](https://github.com/25-percent-matt/neco-sudavi/wiki/Data-import-(PostgreSQL)) 

Field | Data type | Parameters | Notes
 --- | --- | --- | ---
stfips | INTEGER | autoIncrement: true | primary key
areaname | STRING |  | 
occupationcode | STRING |  | 
occupationname | STRING |  | 
baseyear | INTEGER |  | 
base | INTEGER |  | 
projyear | INTEGER |  | 
proj | INTEGER |  | 
change | INTEGER |  | 
percentchange | FLOAT |  | 
avgannualopenings | INTEGER |  | 
population | INTEGER |  | 