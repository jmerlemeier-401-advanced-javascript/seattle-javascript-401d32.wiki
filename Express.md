## Express!!!

- Framework used to build HTTP powered APIs in JS.
  - What is a Framework vs what is a Library
  - Framework: Spaghetti and the code is the meatballs. Framework gives you a lot of code and dev adds pieces.
  - Library: helps you out, give you little utility functions and small peices of code and your code is the majority of the code base.

Express...is a framework.
(React is framework, but it is very flexible. Kind of halfway between framework and library).

Express...is non-opinionated. It is not going to make a lot of decisions for you.

## Middleware

- Sits inbetween the request and the response.

## HTTP Routes

- 200: Happy place, all good ;)

- 400 level and client side, 500 is server side.
- 401: Unauthorized, user lacks credentials
- 404: Classic not found. When the specified location/route does not exist.
- 400: Bad request, client improper request formatting. (ie :suppose to send JSON, but sent a string).
- 500: Server error, this the worst case senario. Server crashed. Error in fucntionality. Not user's fault.