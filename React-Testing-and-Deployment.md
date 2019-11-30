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