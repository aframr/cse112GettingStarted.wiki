This is for a fresh initial setup.

1) Install [node](https://nodejs.org/en/)
2) Clone the repository (replace repository as necessary)
`git clone https://github.com/aframr/cse112GettingStarted.git`  
`cd cse112GettingStarted`  
3) Install express. If this does not work, try removing the global `-g` flag
`npm install express-generator -g`  
4) DO NOT SKIP THIS STEP. `npm install` installs dependencies in the local `node_modules` directory
`npm install`  
5) Install other things..? Again, remove the `-g` flag if it causes problems
`npm install --save -g mocha`  
`npm install gulp-cli  
`npm install --save gulp gulp-apidoc jshint gulp-jshint gulp-mocha`  

6) To run npm for local tests:
`DEBUG=cse112GettingStarted:* npm start` or just `npm start`  
Then check [http://localhost:3000](http://localhost:3000)