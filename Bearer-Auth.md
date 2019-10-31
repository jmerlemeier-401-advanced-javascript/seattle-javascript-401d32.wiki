### Bearer Auth with JWT

![JSON Web Token Bearer Auth](https://cdn.auth0.com/blog/legacy-app-auth/legacy-app-auth-5.png)

# Class 13

## Basic Auth
- sign up with raw string
- sign in is base64 encoded
- this takes strings and gives back tokens

## Bearer Auth
- Verify token and pull out any USER data
- Token contains id tied to user and any info
- Token is required for *Authorization* 
- *Authorization*: once I know who you are, are you authorized to do what you are attempting?
- Check tokens for validity

## JWT
- encodes JSON string
- protects data btwn 2 parties
- takes a public/private key and uses it to decode your information

![JSON web token bearer AUTH](https://miro.medium.com/max/2960/1*tW-8Y2edq04b4__zF0Jm9Q.png)