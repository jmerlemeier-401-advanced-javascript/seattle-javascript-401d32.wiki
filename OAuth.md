### Vocab:
[link](https://aaronparecki.com/oauth-2-simplified/)
- Client
- API/Resource Server
- Authorization Server
- User/Resource Owner

### Creating an App
1. **Register** a new app with the service. You must register a redirect URI to be used for redirecting users to for web server, browser-based, or mobile apps.
2. The service will only **redirect** users to a registered URI.
3. You will receive a **client ID** and optionally a client secret.
4. Get **authorization** from the user.

*** 

## Oauth
- is a standard
- you must create an app on the Oauth providers system.
- you need a redirect URI to your own service. Where they can send your tokens and your user info.
- Client ID, a password for your app, a handshake credential that identifies your aplication as one that is authorized to use the auth providers Oauth.
- Client Secret: kept secret on my server.
- Scopes - what info does your app need from the auth service?

#### 3-way handshake
- **Client (front-end):** that makes use of user info
- **Authorization Server:**  This is the Oauth services server. 
  - 1 for sending a request for GRANT CODE
  - 1 for sending request for Auth Token
  - possibly another for makin a request for user info. 
- **Resource server:** This is your applications server that has protected resources.
- **The User:** the owner of BOTH the auth serveres account info and the owner of the resources servers info. The person who wants access to something. 