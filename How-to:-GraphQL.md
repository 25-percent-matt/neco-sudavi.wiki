### After cloning our project, follow these steps:     

1. `npm install`     
this will install project dependencies

2. `graphql-sequelize` has a couple more dependencies of its own     
`npm i -S pg graphql-relay`

3. `sequelize init --yes`     
Loads a `config.json`

4. See our [DB Setup](https://github.com/25-percent-matt/neco-sudavi/wiki/DB-setup-and-data-import) page to setup database

5. run `nodemon server.js`

6. go to `localhost:4000/graphql`

7. Try a sample query!    
