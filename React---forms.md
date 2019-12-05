### Forms
[reading](https://www.codementor.io/blizzerand/building-forms-using-react-everything-you-need-to-know-iz3eyoq4y)
[Example](https://codesandbox.io/embed/x8omy0p9z)

#### Controlled vs Uncontrolled Components
Keep in mind that "In HTML, form elements such as <input>, <textarea>, and <select> typically maintain their own state and update it based on user input." - [React Docs](https://reactjs.org/docs/forms.html#controlled-components)
* _controlled component: _ An input form element whose value is controlled by React. Write an event handler for every state update. 
* _uncontrolled component: _ form data is handled by the DOM, not React, using refs.


#### Stateful Functional vs Stateless Components
* _Stateful_: Always class components and state initialized with constructor.
* _Stateless_: can be function or class. 

## Form
* initial setup --- Create formContainer and necessary components.
```js
import React, { Component } from 'react';  
import './styles.css';  
import FormContainer from './containers/FormContainer';

class App extends Component {  
  render() {
    return (
      <div className="container">
        <h3>React Form</h3>
        <FormContainer />
      </div>
    );
  }
}

export default App; 
```
* Create formContainer class component with state, handleSubmit, handleClear, and render JSX with dumb components
```js
this.state = {
      newUser: {
        name: '',
        email: '',
        age: '',
        gender: '',
        expertise: '',
        about: ''

      },
```

* Create dumb components: 
```js
import CheckBox from '../components/CheckBox';  
import Input from '../components/Input';  
import TextArea from '../components/TextArea';  
import Select from '../components/Select';
import Button from '../components/Button'
```

