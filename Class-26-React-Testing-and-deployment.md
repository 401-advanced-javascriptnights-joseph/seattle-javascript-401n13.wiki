### Setup to create react app

* $ npm install -g create-react-app
* $ create-react-app my-shiny-app
* cd into the newly created app and start it up with npm start to check that it is working on localhost
* create a git repository for the source code and push it up to a github repo
* $ git init
* $ git add .
* $ git commit -m "Initial commit"
* $ git remote add origin git@github.com:qswitcher/my-shiny-app.git
* $ git push -u origin master

### Deployment Requirements

* Git push triggering: Start a build whenever we push new commits to our repository.
* npm build: We need a node environment that can run the create-react-app build script to generate the js, html, and css files for our application.
* S3: We need a place to actually store and host the files. For AWS we will use the Simple Store Service (S3).
* A CDN: Though it is possible to serve files directly from S3, a much more performant solution will be to serve the files from a Content Delivery Network, which in our case will be CloudFront.

https://medium.com/@jeffreyrussom/react-continuous-deployments-with-aws-codepipeline-f5034129ff0e