# Class 05
## Mongo (PostgreSQL) and NoSQL (MONGO)

SQL vs NoSQL
- SQL is relational: connects table with other tables.
- one universal language that all tables/dbs share.
- Con: can be restrictive when we need things to change.
  - Requires pre-determined tables and fields.
  - This lets us do powerful things like JOINs.
- NoSQL does NOT have a universal language, but is more dynamic. 
- We can alter values and add properties more easily.
- AHH BE CAREFUL OF CORRUPTING previous values.


#### Mongo
- NoSQL
- Mongoose: ORM (object relational mapping), like pg for SQL
- Called collections instead of tables

- `mongod --path-db`
- `mongo`
- `show dbs`
- `use <new name of db>` //it will create db
- `db.collections.find({text: "my awesome message}).pretty`

***

`npm init -y`
`npm install --save mongoose`
`mkdir db`
`mongod --dbpath db`
`mkdir models` //touch messages-schema.js
MAKE SURE update package.json file with scripts

## INDEX.JS
```js
'use strict';

const mongoose = require('mongoose');

const MONGOOSE_URI='mongodb:localhost:27017/class05';

mongoose.connect(MONGOOSE_URI, {
  useNewURLParser: true'
  useUnifiedTopology: true,
});

//CREATE
const Messages = require('./models/messages-schema');

const handleCreate = () => {
  const newMessage = new Messages({text: 'I should be uppercased.'});
  newMessage.save()   //it is able to be manipulated in other file once saved.
    .then(message => console.log('message'))
    .catch(error => console.log('whoops'), err));
};

//FETCH (static, does not come off instance of constructor)
const handleFetch = () => {
  Messages.find({})
    .then(allMessages => console.log(allMessages))
    .catch(err => console.error(err));
}


//==== EXECUTABLE CODE ====
handleCreate();
handleFetch();
```

## MESSAGES-SCHEMA.JS
```js
'use strict';

const mongoose = require('mongoose');

const messages = mongoose.Schema({
  text: { type: String, required: true },
  createdAt: { type: Date, required: true, default: new Date() },
  updatedAt: { type: Date, required: true, default: new Date() },
})
//Mongo gives you an ID, but change it if you want to encode any info. 

//Lifecycle functionality
//not a post request, it means something after the fact
messages.post('find', function(record) {
  console.log(record) //we get back an array
}) 

messages.post('save', function(record) {
  record.text = record.text.toUpperCase();
})

const model = mongoose.model('messages', messages);

module.exports = model;

```

##### No join, so need virtual join.. 🍰 


***

## TESTING, supergoose
- mocking a mongo db? use library called mongodb memory server.
`npm install --save mongodb-memory-server`

## __tests__/supergoose.js 
```js
'use strict';

const mongoose = require('mongoose');
const MongoMemoryServer = require('mongodb-memory-server').default;

let mongoServer;

async function startDB() {
  mongoServer = new MongoMemoryServer();

  const mongoURI = await mongoServer.getConnectionString();

 const mongooseOptions = {
   useNewURLParser: true'
   useUnifiedTopology: true,
 }

  await mongoose.connect(mongoURI, mongooseOptions);

}

async function stopDB(){
   await mongoose.disconnect();

   beforeAll(startDB);
   afterAll(stopDB); 

  //Quality of life
  if (!module.parent) {
    describe('supergoose', () => {
      it('can connect', async () => {
        expect(mongoose.connection.db).toBeDefined();
      });
    });
  }
}

```
## __tests__/messages.test.js
```js
'use strict';

const Messages = require('../models/messages-schema');
//const messages = new Messages();

require('./supergoose.js');

describe('Messages Model', () => {
  it ('Can create a new message', (done) => {
    const newMessage = new Messages({ text: 'testing messages'})
    newMessage.save()
      .then(message => {
        expect(message.text).toBe('testing messages');
        done();
      }).catch(err => {
         console.log(err);
         done();
      });
  });
}) 

```













