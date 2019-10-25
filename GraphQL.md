## Creating A GraphQL Server With Node.js And Express, S. Eschweiler - 2018

[link](https://medium.com/codingthesmartway-com-blog/creating-a-graphql-server-with-node-js-and-express-f6dddc5320e1)

***

### Lecture Notes

- REST has a lot fo endpoints and methods, GraphQL has one.
- GraphQL: Let's just use **one schema** that takes in possible queries and you can specify what data you want. Then it resolves. 
EX: query comments, filter by id, and I just want to content and the data back. 
- GraphQL functions by letting developers specifiy a schema, which has a list of queries that can be performed on data, and their respective resolvers:
- Resolver is just whatever operations are needed to fulfill a query.

```js
type Query {
  people: [peopleTypes]
}

{
  people: () => people.find();
}
```

#### Take an exisiting API and turning it into a GraphQL API
`npm install express graphql express-graphql`


SERVER.JS
//express server with graphQL 
```js
'use strict';

const express = require('express');
const { buildSchema } = require('graphql');
const expressGraphql = require('express-graphql');
const router = express.Router();

const app = express();

const simpleSchema = buildSchema(`
  type Query {
    message: String
  }
`); //make sure use backticks

const simpleResolver = {
  message: () => 'Hey there!',
}

const graph = expressGraphQL({
  schema: simpleSchema,
  rootValue: simpleResolver,
  graphiql: true
})

app.use(router);

app.listen(3000, () => console.log(`Server up on 3000`);
```

Then run `node server.js`
Then go to browser: localhost:3000/graphql

***


CREATE MEMORY.JS
//will handle in memory query
```js
'use strict'

const express = require('express');
const { buildSchema } = require('graphql');
const expressGraphql = require('express-graphql');
const router = require('./memory.js');

const people = [
  {id: 1, firstName: 'Jim', lastName: 'Singh', role: student}
  {id: 2, firstName: 'Nance', lastName: 'Johansson', role: teacher}
  {id: 3, firstName: 'Tatiana', lastName: 'Rubinski', role: student}
];

const schema = buildSchema(`
  type Query {
    person(id: INT!): Person
    people(lastName: String!, role: String): [Person]
  }

  type Person {
    id: Int
    firstName: String
    lastName: String
    role: String
  }
`)

const getPerson = function(args) {
  let id = args.id;
  return people.filter(person => {
    return person.id == id;
  })[0];
}

const getPeople = function (args) {
  if(Object.keys(args).length) {
   return people.filter(person => {
    return (args.lastName ? args.lastName === person.lastName : true)//if person.lastname is in the args, get the last name or the role.
      (args.role ? args.role == person.role : true);
   });
  } else {
      return people;
  }
}

//define resolvers for queries
const root = {
  person: getPerson,
  people: get People,
}

const graph = expressGraphql({
  schema: schema,
  root: root,
  graphiql: true
})

router.use('/graphql', graph);

module.exports = router;


```









