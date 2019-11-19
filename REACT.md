### Resources: 
[React Hello World](https://reactjs.org/docs/hello-world.html) .  
[Intro to JSX](https://reactjs.org/docs/introducing-jsx.html) .  
[Rendering Elements](https://reactjs.org/docs/rendering-elements.html) .  
[Make Tic-Tac-Toe with React](https://reactjs.org/tutorial/tutorial.html) .  
[Tic-Tac-Toe Codepen](https://codepen.io/gaearon/pen/oWWQNa) . 
[Awesome React Github](https://github.com/enaqx/awesome-react) .  
[SASS](https://sass-lang.com/) . 

***

### Bookmarks:
[React Cheat Sheet](https://devhints.io/react) .  
[React Cheat Sheet 2](https://reactcheatsheet.com/) .  
[SASS Cheat Sheet](https://devhints.io/sass) .  
[SASS Playground](https://www.sassmeister.com/)

***

* React is a declarative, efficient, and flexible JavaScript library for building user interfaces.
* Pieces of code are called 'components'. Components contain both _logic_ and _markup_.
* JSX produces React “elements”
  `const element = <h1>Hello, world!</h1>;`
* Each React element is a Javascript Object.
* To “remember” things, components use state.
* All React component classes that have a constructor should start it with a super(props) call.
* Use a function to embed the result (user) into an h1 element:
```
function formatName(user) {
  return user.firstName + ' ' + user.lastName;
}

const user = {
  firstName: 'Harper',
  lastName: 'Perez'
};

const element = (
  <h1>
    Hello, {formatName(user)}!
  </h1>
);

ReactDOM.render(
  element,
  document.getElementById('root')
);
```
* You can also use **if** statements and **for** loops
```
function getGreeting(user) {
  if (user) {
    return <h1>Hello, {formatName(user)}!</h1>;
  }
  return <h1>Hello, Stranger.</h1>;
}
```
***
# React Tutorial, Mosh Hamedani
[link](https://www.youtube.com/watch?v=Ke90Tje7VS0)

## Build shopping cart app
* Building components (independent and reusable). Together they make UI interfaces.
* Every React app is a tree of components starting with the root 'app'.

```js
//basic component

class Main extends React.Component{
  state = {};
  render() {
  }
}
```