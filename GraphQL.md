## Creating A GraphQL Server With Node.js And Express, S. Eschweiler - 2018

[link](https://medium.com/codingthesmartway-com-blog/creating-a-graphql-server-with-node-js-and-express-f6dddc5320e1)

***

### Lecture Notes

- REST has a lot fo endpoints and methods, GraphQL has one.
- GraphQL: Let's just use **one schema** that takes in possible queries and you can specify what data you want. Then it resolves. 
EX: query comments, filter by id, and I just want to content and the data back. 
- GraphQL functions by letting developers specifiy a schema, which has a list of queries that can be performed on data, and their respective resolvers:
- Resolver is just whatever operations are needed to fulfill a query.

``js

type Query {
  people: [peopleTypes]
}

{
  people: () => people.find();
}



```

