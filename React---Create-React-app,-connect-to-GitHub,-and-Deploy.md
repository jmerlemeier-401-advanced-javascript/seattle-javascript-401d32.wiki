### Enzyme
- "Enzyme is a JavaScript Testing utility for React that makes it easier to test your React Components' output."([link](https://airbnb.io/enzyme/))
- Install using npm: `npm i --save-dev enzyme enzyme-adapter-react-16` 
- Peer Dependencies needed: `peer dependencies on react and react-dom`
- Top-level configure in testing file: 
```
import Enzyme from 'enzyme';
import Adapter from 'enzyme-adapter-react-16';

Enzyme.configure({ adapter: new Adapter() });
```
- Can I use Enzyme with Jest? YES ([link](https://airbnb.io/enzyme/docs/guides/jest.html))

***

### Create-React-App and Deployment with AWS CloudPipline 
- Question the author tackles: "I was interested in building a continuous integration pipeline for a create-react-app starter app using AWS." ([link](https://medium.com/@jeffreyrussom/react-continuous-deployments-with-aws-codepipeline-f5034129ff0e))


- STEPS:
1. Set up React App: 
``` 
$ npm install -g create-react-app
$ create-react-app my-shiny-app
```
2. cd into newly created app and run `npm start`
3. Use CLI to create git repo
```
*Create an empty repo on your github (you will use that link when you make the remote below)
*First make sure delete any .git directory associated with this repo.
$ git init
$ git add .
$ git commit -m "Initial commit"
$ git remote add origin https://github.com/jmerlemeier-401-advanced-javascript/basic-react-app.git
$ git push -u origin master
```
4. Decide what service you want to deploy on ([link](https://create-react-app.dev/docs/deployment/))
  - AWS Amplify
  - Netlify
  - FireBase
  - GitHub Pages 
  - Heroku