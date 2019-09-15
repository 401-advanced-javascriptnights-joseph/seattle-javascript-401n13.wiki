**React Router**

* React Router v4 is a pure React rewrite of the popular React package.
* React Router has been broken into three packages: react-router, react-router-dom, and react-router-native.
* React Router Installation - `npm install --save react-router-dom`
* <BrowserRouter> should be used when you have a server that will handle dynamic requests (knows how to respond to any possible URI).
* <HashRouter> should be used for static websites (where the server can only respond to requests for files that it knows about).
* Rendering a router:
     * `import { BrowserRouter } from 'react-router-dom';

ReactDOM.render((
  <BrowserRouter>
    <App />
  </BrowserRouter>
), document.getElementById('root'));`

- [React Router](https://blog.pshrmn.com/simple-react-router-v4-tutorial/)
