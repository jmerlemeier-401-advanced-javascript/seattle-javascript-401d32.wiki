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

router.use('/graphql', graph);

app.use(router);

app.listen(3000, () => console.log(`Server up on 3000`);


```

Then run `node server.js`
Then go to browser: localhost:3000/graphql




