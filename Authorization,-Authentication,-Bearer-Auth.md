# Class 14

## Auth - orization
- Authentication: as a user, "who are you?"
  - Basic (string based Auth):
    - Signup: Give us credentials -> take those credentials, make a user (User.save()), and send back a token.
         STRING --> TOKEN
    - Signin: User gives us encoded username/email plus their password.
      1. Decode their credentials
      2. Query the DB
      3. If the user if found we compare the password, with their encrypted password.
      4. We send them their token.
    - Oauth: Using a third party to handle authentication (who the user is).
      1. User clicks link and says: I want to use this service, but I need to give them credentials, will you do that for me google/github/linkedIn
      2. User gives Auth service their credentials.
      3. Send an _Authorization code_ to our resource server.
      4. Ping the auth service back asking for a token. 
      5. Auth service gives our token -> Resource server requests user info with token.
        - Resource server requests the users info with the token.
- Bearer (token) Auth - entication
  - User makes a request for resources using a token. 
  - If token checks out, we just send them their requested resources.
  - We also send them a new token. New token with every new request. 