### 1. Generate React Boilerplate

```
$ npx create-react-app@3.x redux-bookstore
npx: installed 99 in 11.58s

Creating a new React app in /redux-bookstore.

Installing packages. This might take a couple of minutes.
Installing react, react-dom, and react-scripts with cra-template...

yarn add v1.21.1
[1/4] Resolving packages...
[2/4] Fetching packages...
.
.
Happy hacking!
```

### 2. Add to GitHub

```
$ git init
$ git add .
$ git commit -m "first commit"
$ git remote add origin https://github.com/geraldgsh/redux-bookstore.git
$ git push -u origin master
```

### 3. Delete any unnecessary file or asset

```
redux-bookstore
├── README.md
├── node_modules
├── package.json
├── .gitignore
├── public
│   ├── favicon.ico
│   ├── index.html
│   └── manifest.json
└── src
    ├── index.js
    ├── index.css
    ├── 
    ├── 
    ├── 
    ├── 
    └── 
```

### 4. Create new Git branch: development and set as default branch

```
$ git checkout -b development
Switched to a new branch 'development'
D       src/App.css
D       src/App.js
D       src/App.test.js
D       src/logo.svg
D       src/serviceWorker.js
D       src/setupTests.js

$ git add .

$ git commit -m 'second commit'
[development 0c52924] second commit
 6 files changed, 226 deletions(-)
 delete mode 100644 src/App.css
 delete mode 100644 src/App.js
 delete mode 100644 src/App.test.js
 delete mode 100644 src/logo.svg
 delete mode 100644 src/serviceWorker.js
 delete mode 100644 src/setupTests.js

$ git push -u origin development
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 8 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 317 bytes | 317.00 KiB/s, done.
Total 3 (delta 1), reused 0 (delta 0)
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
remote:
remote: Create a pull request for 'development' on GitHub by visiting:
remote:      https://github.com/geraldgsh/redux-bookstore/pull/new/development
remote:
To https://github.com/geraldgsh/redux-bookstore.git
 * [new branch]      development -> development
Branch 'development' set up to track remote branch 'development' from 'origin'.
```

### 5. Initiate NPM 

```
$ npm init -y
Wrote to /mnt/d/Google_Drive/Microverse/6.React/redux-bookstore/package.json:

{
  "name": "redux-bookstore",
  "version": "0.1.0",
  "private": true,
  "dependencies": {
    "@testing-library/jest-dom": "^4.2.4",
    "@testing-library/react": "^9.3.2",
    "@testing-library/user-event": "^7.1.2",
    "react": "^16.13.1",
    "react-dom": "^16.13.1",
    "react-scripts": "3.4.1"
  },
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test",
    "eject": "react-scripts eject"
  },
  "eslintConfig": {
    "extends": "react-app"
  },
  "browserslist": {
    "production": [
      ">0.2%",
      "not dead",
      "not op_mini all"
    ],
    "development": [
      "last 1 chrome version",
      "last 1 firefox version",
      "last 1 safari version"
    ]
  },
  "description": "This project was bootstrapped with [Create React App](https://github.com/facebook/create-react-app).",
  "main": "index.js",
  "devDependencies": {},
  "repository": {
    "type": "git",
    "url": "git+https://github.com/geraldgsh/redux-bookstore.git"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "bugs": {
    "url": "https://github.com/geraldgsh/redux-bookstore/issues"
  },
  "homepage": "https://github.com/geraldgsh/redux-bookstore#readme"
}
```

### 6. Install packages

```
$ npm install prop-types react react-dom react-redux react-scripts redux --save

+ prop-types@15.7.2
+ react-redux@7.2.0
+ react-dom@16.13.1
+ redux@4.0.5
+ react-scripts@3.4.1
+ react@16.13.1
added 269 packages from 137 contributors, removed 164 packages, updated 1357 packages and audited 931423 packages in 122
.302s

58 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities
```

### 7. Install Eslint

```
$ npm install eslint eslint-config-airbnb --save-dev

+ eslint-config-airbnb@18.1.0
+ eslint@6.8.0
added 2 packages from 3 contributors, removed 7 packages, updated 4 packages and audited 931697 packages in 14.98s

57 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities
```

### 8. Initiate ESLint

```
$ eslint --init
? How would you like to use ESLint? To check syntax, find problems, and enforce code style
? What type of modules does your project use? JavaScript modules (import/export)
? Which framework does your project use? React
? Does your project use TypeScript? No
? Where does your code run? Browser
? How would you like to define a style for your project? Use a popular style guide
? Which style guide do you want to follow? Airbnb: https://github.com/airbnb/javascript
? What format do you want your config file to be in? JSON
Checking peerDependencies of eslint-config-airbnb@latest
The config that you've selected requires the following dependencies:

eslint-plugin-react@^7.19.0 eslint-config-airbnb@latest eslint@^5.16.0 || ^6.8.0 eslint-plugin-import@^2.20.1 eslint-plu
gin-jsx-a11y@^6.2.3 eslint-plugin-react-hooks@^2.5.0 || ^1.7.0
? Would you like to install them now with npm? Yes

+ eslint-config-airbnb@18.1.0
+ eslint-plugin-import@2.20.2
+ eslint-plugin-react@7.19.0
+ eslint@6.8.0
+ eslint-plugin-jsx-a11y@6.2.3
+ eslint-plugin-react-hooks@2.5.1
added 11 packages from 5 contributors, removed 7 packages, updated 6 packages and audited 932373 packages in 13.568s

50 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities

Successfully created .eslintrc.json file in /gamestore
```

### 9. Add Linter files

Copy [files](https://github.com/microverseinc/linters-config/tree/master/react-redux) into root folder

### 10. Heroku Setup

```
$ heroku login
 »   Warning: heroku update available from 7.35.0 to 7.39.2.
heroku: Press any key to open up the browser to login or q to exit:
Opening browser to https://cli-auth.heroku.com/auth/cli/browser/be4a6f66-dbab-401e-ac8b-58c4ab28db88
heroku: Waiting for login...
Logging in... done
Logged in as 

$ heroku create redux-bkstore --buildpack mars/create-react-app
 »   Warning: heroku update available from 7.35.0 to 7.39.2.
Creating gamestor... done
Setting buildpack to mars/create-react-app... done
https://gamestor.herokuapp.com/ | https://git.heroku.com/gamestor.git

$ git push heroku milestone-1:master
Enumerating objects: 38, done.
Counting objects: 100% (38/38), done.
Delta compression using up to 8 threads
Compressing objects: 100% (38/38), done.
Writing objects: 100% (38/38), 350.46 KiB | 7.96 MiB/s, done.
Total 38 (delta 8), reused 0 (delta 0)
remote: Compressing source files... done.
remote: Building source:
remote:
.
.
.
remote:
remote: Verifying deploy... done.
To https://git.heroku.com/redux-bookstore.git
 * [new branch]      env -> master
```