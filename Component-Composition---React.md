### Understanding the Component Lifecycle
![lifecycle](https://cdn-media-1.freecodecamp.org/images/1*U13Mlxz_ktcajaeJCyYkwg.png)

There are 3 stages: Mounting, Updating, and Unmounting.
- A change in state/props triggers Update and a removal from the virtual DOM triggers Unmounting. 
- Steps in the Mounting Phase:
```js
class App extends React.Component {
  constructor(props) {
    super(props)
    console.log('Hello from constructor')
  }

  static getDerivedStateFromProps() {
    console.log('Hello from before rendering')
  }
  componentDidMount() {
    console.log('Hello from after mounting')
  }
  render() {
    console.log('Hello from render')

    return (
      <div>Hello!</div>
    );
  }
}

ReactDOM.render(
  <App />, 
  document.getElementById('app')
);
```

Console Output in order: 
1. hello from constructor
2. hello from before rendering
3. hello from render
4. hello from after mounting

The only way to change state is `setState()` (asynchronous) 