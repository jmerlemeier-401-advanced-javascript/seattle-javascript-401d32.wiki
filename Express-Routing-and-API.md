### Routing with Express

```js
// get an instance of router
var router = express.Router();

// home page route (http://localhost:8080)
router.get('/', function(req, res) {
    res.send('im the home page!');  
});

app.use('/', router);
```

- express.Router()
  - basic routes
  - authenticated routes
  - API routes

WHY?
- Modular.

Want to do something before a request is processed?
- Use middleware
- great for authenticating users or logging data analytics

Middleware
```js
// route middleware that will happen on every request
router.use(function(req, res, next) {

    // log each request to the console
    console.log(req.method, req.url);

    // continue doing what we were doing and go to the route
    next(); 
});
```

There is even Route Middleware for Parameters.

Conclusion for the reading ([link](https://scotch.io/tutorials/learn-to-use-the-new-router-in-expressjs-4))
- Use express.Router() multiple times to define groups of routes
- Apply the express.Router() to a section of our site using app.use()
- Use route middleware to process requests
- Use route middleware to validate parameters using .param()
- Use app.route() as a shortcut to the Router to define multiple requests on a route
