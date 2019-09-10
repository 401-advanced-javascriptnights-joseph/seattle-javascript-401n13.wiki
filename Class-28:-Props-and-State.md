### setState()
* Update to a component state should be done using setState()
* You can pass an object or a function to setState()
* Pass a function when you can to update state multiple times
* Do not depend on this.state immediately after calling setState() and make use of the updater function instead.

### Components & Props
* Components let you split the UI into independent, reusable pieces, and think about each piece in isolation.
* Components are like JavaScript functions.
* Components accepts arbitrary inputs (called “props”) and return React elements describing what should appear on the screen.
* Whether you declare a component as a function or a class, it must never modify its own props.
`function sum(a, b) {
  return a + b;
}`
Such functions are called “pure” because they do not attempt to change their inputs, and always return the same result for the same inputs.

In contrast, this function is impure because it changes its own input:

`function withdraw(account, amount) {
  account.total -= amount;
}`
* **All React components must act like pure functions with respect to their props.**

Resources:
* [setState()](https://css-tricks.com/understanding-react-setstate/)
* [components and props](https://reactjs.org/docs/components-and-props.html)