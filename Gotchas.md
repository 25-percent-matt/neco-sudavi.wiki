### Original data
* Column names 'ID.x' and 'ID.y' not usable in many databases
* 'StudentDebtOwe' column contains decimal points
* Some text fields have [very long strings](https://github.com/devMattO/New-Coders-Survey-Data-Visualizations/wiki/Field-definitions)

### GraphQL
* GraphQL needs parameters on which columns to receive as results. To enable the `app.use('/chartQuery/:id'` dynamic link in server.js, the queries in queries.js return columns called _**Response**_ (response to the survey question) and _**Count**_ (the tally of each response). Additional queries called the same way will need the same 2 columns with the same data types.

### New data & queries
* Some BLS data is incomplete. There's no data for Rhode Island, and no population info for Washington, DC and Puerto Rico.