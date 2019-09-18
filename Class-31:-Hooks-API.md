### HOOKS
* Make classes more like functions
* Makes functions a little bit easier 
* nested functions
* `Import React, { useState, useEffect } from "react"`
* `export default function functionNameHere(props)`
* `useState()` - default value; whatever is passed in
* `useEffect()` - when something changes, do something
      * is like `componentDidUpdate()` for classes
      * insert functions 
      * `addEventListener("string", function)` or `removeEventListener("string", function)`
* Hooks uses "getters" and "setters"
      * EXAMPLE: `const [firstName, setFirstName] = useState("John")`  //firstName --> getter & setFirstName --> setter
      * EXAMPLE: `const [windowWidth, setWindowWidth] = useState(window.outerWidth)`