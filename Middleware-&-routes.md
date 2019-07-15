**### Order of operation**

The order you place your middleware and routes is very important. Everything will happen in the order that they appear. This means that if you place your middleware after a route, then the route will happen before the middleware and the request will 
end there. Your middleware will not run at that point.

**### Keypoints**

* Use express.Router() multiple times to define groups of routes
* Apply the express.Router() to a section of our site using app.use()
* Use route middleware to process requests
* Use route middleware to validate parameters using .param()
* Use app.route() as a shortcut to the Router to define multiple requests on a route

https://scotch.io/tutorials/learn-to-use-the-new-router-in-expressjs-4