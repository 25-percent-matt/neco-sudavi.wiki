2016-08-18 2:55pm

### Files changed:

* schema.js
* migrations/20160819004006-create_surveymetadata_table.js 
* surveymetadata.csv

### Change notes: 

* Added metadata table with field labels, record counts, % of total responses
* Updated wiki to include info on importing data for the metadata table

2016-08-10 2:55pm

### Files changed: 

* 2016-FCC-New-Coders-Survey-Data.csv.zip
* migrations/20160810014610-surveydata_table.js

### Change notes: 

* Updated [db migration setup](https://github.com/devMattO/New-Coders-Survey-Data-Visualizations/blob/master/migrations/20160810014610-surveydata_table.js) to account for unusually long answer in [some text fields](https://github.com/devMattO/New-Coders-Survey-Data-Visualizations/wiki/Field-definitions). 
* Updated [CSV](https://github.com/devMattO/New-Coders-Survey-Data-Visualizations/blob/master/2016-FCC-New-Coders-Survey-Data.csv.zip) to remove decimal points in some number fields.