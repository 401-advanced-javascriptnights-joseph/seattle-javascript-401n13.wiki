* Context is designed to share data that can be considered “global” for a tree of React components, such as the current authenticated user, theme, or preferred language. 
* Context object accepts a displayName string property.
* `const MyContext = React.createContext(/* some value */);`
* `MyContext.displayName = 'MyDisplayName';`
* Context.Provider `<MyContext.Provider value={/* some value */}>`
* Every Context object comes with a Provider React component that allows consuming components to subscribe to context changes.


reference:
[context](https://reactjs.org/docs/context.html)