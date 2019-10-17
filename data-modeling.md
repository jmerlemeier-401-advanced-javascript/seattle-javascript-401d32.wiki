### Class 04

## Data Modeling

#### What?
- Taking Real World data and finding a correlation in a computer language. 
ex: boolean: things with a binary state.
- Starts conceptually => Stated logic.
- The output of data modeling in known as a schema.

### CRUD
- 4 behaviors of our data
1. Create
2. Read
3. Update
4. Delete

#### Interfacing with our data
- What is our API
- REST API : strings - routes, controllers - methods on objects.
- The specific mean in which data models interact with our persistent layer. 
  - SQL db, MongoDB, ect.
- Normalization and Validation: Shaping data so it is consistent and scalable. Knowing when to update or remove stale data.


Interface: (from UI down to controller level and this is the interface with our persistence layer.
```js
let categories = new Category();
categories.create({name: test1}) //create
categories.get() //read
categories.update(1, {name: test2})
categories.delete(1); //Delete
```

Our Persistence Layer
```js
class categories {
  constructor() {
  this.schema = schema;
  this.data = [];
  }

  delete();
  get();
  update();
  create();
}
```
***

Create a thing? USE CLASSES OR CONSTRUCTORS

```js
//file name is messages.js
'use strict'

const uuid = require('uuid/v4');

const schema = {
  id: {type: String, required: true},
  text: {type: String, required: true},
  createdAt: {type: String, required: true},
  updatedAt: {type: String, required: true}
}

class Message {
  constructor() {
    this.schema = schema;
    this.data = [];
  }
  
  get(id) {
    let response = this.data;
    if (id) {
      response = response.filter((message) => message.id == id) . //will run a loop
    }
    return response;
  }

  create(record) {
    let newMessage = this.sanitize(record) //runs a check
    if (newMessage.id) {
      this.data.push(newMessage);
    }
    return newMessage;
  }

  update() {
    let newMessage = this.sanitize(record)
  }

  delete() {

  }

  sanitize(entry) {
  //runs the check on whether or not you should be able to modify any part of data(create, update)
  //check the type for keys
  //Make sure our output matches the schema, without putting too much effort on the user. 
  //We will assign id, createdAt, and updatedAt
    
    let valid = true;
    let record = {};//results we pass back

    Object.keys(this.schema).forEach(field => {
      if(this.schema[field].required) {
        if (entry[field]) {
          record[field] = entry[field];
        } else {
          if (field === 'id') {
           record.id = uuid();
          } else if (field === 'createdAt') {
           record.createdAt = new Date();
          } else if (field === 'updatedAt') {
           record.updatedAt = new Date();
          }
        }
       } else {
         valid = false;
       }
      } 
    });
    return valid ? record : undefined;
  }
}

module.exports = Messages;

```

```js
//make directory __tests__
/make file message.test.js

'use strict';

const Messages = require('../models/messages');

describe('Messages Model', () => {
  
  let messages;

  beforeEach( () => {
    messages = new Messages();
  });

  it('Can create and fetch a new message', () => {
    let newMessage = { text: 'test message'};

    const message = message message.create(newMessage);
    const allMessages = message.get();
    expect(message.text).toBe('test message');
    expect(message.id).toBeDefined();
    expect(allMessages.length).toBe(1);
  });
});


```

- use a library `npm install --save uuid`






***

### What is Data Modeling by Michelle Knight - 2017

[link](https://www.dataversity.net/what-is-data-modeling/)

![Data modeling image](https://upload.wikimedia.org/wikipedia/commons/5/5d/4-3_Data_Modelling_Today.svg)
image from wikipedia

According to the Data Management Book of Knowledge (DMBOK), Data Modeling is:
_“The process of discovering, analyzing, representing, and communicating data requirements in a precise form called the data model.” And “data models depict and enable an organization to understand its data assets.”_

#### 3 types
* Logical: descriptions of columns and tables
* Physical: physical ways to store data
* Conceptual: describes the scope of the model.