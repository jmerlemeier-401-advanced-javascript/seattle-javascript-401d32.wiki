## Mongoose Virtuals

- categories.virtual -->
- Let us populate a virtual field that does not formally exist on our schema.
- WE do not want to add a bunch of products to our array, expensive and prone to bugs. 
- We can combine lifecycle hooks to take fields that match on separate models (instances of schema) and associate them. This is like a JOIN in SQL. 

//SERVER.JS
```js
'use strict'

const express = require('express');
const mongoose = require('mongoose');

const categories = require('./categories');
const products = require('./products');

const mongooseOptions = {
  useNewUrlParser:true,
  useCreateIndex: true,
};

mongoose.connect('mongodb://localhost:27017/nameofDB', mongooseOptions);

const app = express();
app.use(express.JSON());

app.get('/categories', async (req, res) => {
  const data = await categories.find({})
  res.send(data);
})

app.post('/categories', () => {
  const newCategory = new categories(req.body);
  const data = newCategory.save();
  res.send(data);
})

app.put('/categories', () => {})
app.delete('/categories', () => {})
```

MONGOOSE SCHEMA for PRODUCTS.JS
```js

const mongoose = require('mongoose');

const products = mongoose Schema({
  name: String,
  category: String,
});

module.exports = mongoose.model('products', products);

```

MONGOOSE SCHEMA for CATEGORIES.JS
```js
'use strict';

const mongoose = require('mongoose');

const categories = mongoose.Schema({
  name: String,
  description: String,
}, {
  toObject: { virtual: true },
}, {
  toJSON: { virtual: true }
});

categories.virtual('products', {
  ref: 'products', //same name as specified schema
  localField: 'name', //use name to find other products
  foreignField: 'category'
  justOne: false,
})

categories.pre('find', function() {
  try{
    this.populate('products')
  } catch(e) {
    console.error('Find Categories error'); 
  }
})

module.exports = mongoose.model('categories', categories);

```




