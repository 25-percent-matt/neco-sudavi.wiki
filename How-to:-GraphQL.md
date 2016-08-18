### After cloning our project, follow these steps:     

1. `npm install`     
this will install project dependencies

2. `graphql-sequelize` has a couple more dependencies of its own     
`npm i -S pg graphql-relay`

3. `sequelize init --yes`     
Loads a `config.json`

4. See our [DB Setup](https://github.com/25-percent-matt/neco-sudavi/wiki/DB-setup-and-data-import) page to setup database
 * **Important:** You'll need to set up the `config.json` file to connect to your DB. 

5. run `nodemon server.js`

6. go to `localhost:4000/graphql`

7. Try a sample query!    
