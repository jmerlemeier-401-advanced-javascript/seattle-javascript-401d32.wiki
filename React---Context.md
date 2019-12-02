### Context
- Passing data through a component tree without using _props_.
- Helpful when many nested components require the data.
- Use sparingly

`const MyContext = React.createContext(defaultValue);`
`<MyContext.Provider value={/* some value */}>`