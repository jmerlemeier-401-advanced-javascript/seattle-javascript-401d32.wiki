### HTTP

- can be done in a RESTful or non-RESTful way.
- the language used by machines to talk to each other.
- Start: a verb get, post, patch, delete
- Location: like localhost3000
- Request/Response

### REST

- NEEDS AN ENDPOINT
- representational Static Transfer (example: Postman)
- a client wants some info 
- a design pattern that utilizes HTTP
- our HTTP verbs represent what action is being performed:
   * GET for fetching
   * POST for creating 
   * PATCH/PUT to change/replace an item
   * DELETE for removing an item
- Our location is always going to include a resource:
   * /categories
   * /products
   * For every resource, we represent the functionality performed with a verb + resource. 
   * If we want specifics add params
- Design State
   * Backend is stateless - do not care about users or pages. All the know is: "I need to handle this one request." They handle request and return appropriate info. 
   *The Client is responsible for state. It traditionally saves this to its URL. 







