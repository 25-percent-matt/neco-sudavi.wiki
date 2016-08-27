[The Waffle Board](https://waffle.io/25-percent-matt/neco-sudavi)

### What's new

_Post updates & date here_

**2016-08-26 7:45pm**

* **URGENT:** Need to fix digitalocean deployment
* Fade-in effect on bio polaroids
* Personal bios done, minor styling still needed
* Live updating for state entry field changed to dropdown menu

**2016-08-25 7:15pm**

* Aggregate queries for charts now in separate file queries.js
* schema.js refactored to call queries & pull from DB
* Server.js refactored to minimalize business logic and use graphql & sequelized queries to build charts
* [newcoders.tech](http://newcoders.tech/) updated with current build

**2016-08-25 11:15am**

* Fixed null values in chart data (server.js)
* New domain: [newcoders.tech](http://newcoders.tech/)
* Funky-fresh styling

**2016-08-24**

* Added [Projections table](https://github.com/25-percent-matt/neco-sudavi/wiki/Field-definitions:-projections) to include BLS data. **This is a dependency for some sequelize functions.**

**2016-08-18 2:55pm**

* Added [metadata table](https://github.com/25-percent-matt/neco-sudavi/wiki/Field-definitions:-surveymetadata) `surveymetadata` with field labels, record counts, % of total responses. This is very similar to the [data completeness](https://github.com/25-percent-matt/neco-sudavi/wiki/) chart. Also added to /models directory.
* Updated wiki to include info on [importing data for the metadata table](https://github.com/25-percent-matt/neco-sudavi/wiki/Data-import-(PostgreSQL)).

**8/13/16 9:45am**

* As of last night, pushed changes for basic layout of front page

**8/11/16 12:15pm**

* Added surveydata to /models directory. **This is a dependency for some sequelize functions.**
* Updated app.js to log data received
* server.js logs requests, and will return a single record from the /api/stuff path

**8/10/16**

**Documentation**

* [Change log](https://github.com/25-percent-matt/neco-sudavi/wiki/Change-log)
* [Data completeness](https://github.com/25-percent-matt/neco-sudavi/wiki/Data-completeness)
* Field definitions: [surveydata table](https://github.com/25-percent-matt/neco-sudavi/wiki/Field-definitions:-surveydata), [surveymetadata table](https://github.com/25-percent-matt/neco-sudavi/wiki/Field-definitions:-surveymetadata), [projections table](https://github.com/25-percent-matt/neco-sudavi/wiki/Field-definitions:-projections)
* [How to import data](https://github.com/25-percent-matt/neco-sudavi/wiki/Data-import-(PostgreSQL))
* [Gotchas](https://github.com/25-percent-matt/neco-sudavi/wiki/Gotchas)
* [D3 Resources](https://github.com/25-percent-matt/neco-sudavi/wiki/D3-Resources)

**Team**
* New team channel: '25_percent_matt'