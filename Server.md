# Overview
This page outlines the basic details behind the server and how to work with the dev server and the production server.

### Technical Details
* Uses an [Express Framework](https://expressjs.com/).
* Current production version does not have a gated flow, but other branches outlined below have gated logic that is intended for future use.
      - finn_website_1.0_gated
* The server is set up to run on Heroku.

# Production Server
The production server is fully set up to run Heroku and currently in the Heroku pipeline. To test develop server logic the production server should be used, NOT the dev_server. The dev_server is used to build and test front end components.
### File Structure
This outlines the file structure of the production server.
* Public Directory: Holds all of the front end folders and files.
* server.js: Outlines the core logic.
* Server Directory: Holds all of the routes and directory files. There is also a session checker file that is used for a gated flow if needed.

# Dev Server
The dev_server is used to test and build production components. Outlined below is step by step instructions on how to use the dev_server when developing the front end.
1. Start the dev_server by running the following [gulp](https://gulpjs.com/) command => `gulp dev_server --gulpfile gulp.js`
2. Either create a new component or child component if you are developing something new. Then load the component onto the browser by going to the following url. localhost:3000/component-name/example/index.html
