When you are writing code for a project, eventually it will be time to go live. All my previous years, I was just working with HTML, CSS and client side JavaScript, so there were tons of free options to host my projects, just like like GitHub Pages.     
This time, I am working with nodeJS and hosting this application is a bit more difficult and a lot more different. I need to find an online hosting enviroment that work with nodeJS projects.

There are a couple different hosting services out there but I want to focus on Heroku because most of the other services you'll have to pay to deploy and I just won't consider this for now.

### Heroku
* Easy to deploy
* Easy to learn
* Free option
* Github integration

### How does Heroku work?
You'll have to read some documentation and take some essential steps before you'll get to host your application to Heroku.

#### Step 1: Install Heroku in terminal 
I am using macOS, if your using another operation system, these steps may differ.    
```
$ brew install heroku/brew/heroku
```

#### Step 2: Login with a Heroku account
```
$ heroku login
heroku: Press any key to open up the browser to login or q to exit
 ›   Warning: If browser does not open, visit
 ›   https://cli-auth.heroku.com/auth/browser/***
heroku: Waiting for login...
Logging in... done
Logged in as me@example.com
```

#### Step 3: Check dependencies
It's important to double check if you'll have these dependendies installed and preferably the latest versions.
* node
* NPM
* git

It's also crucial that you'll have a local version of the application that you want to deploy. If not, clone the project from github:
```
git clone ....
```
#### Step 4: Define a Procfile
Use a Procfile, a text file in the root directory of your application, to explicitly declare what command should be executed to start your app.
```
web: npm start
```
The `web` is important, it declares that this application will be attached to the HTTP routing stack of Heroku. The `start` command is linked to the start script in the package.JSON

#### Step 5: Create a start script in package.JSON
```
"scripts": {
    "start": "node index.js"
```

#### Step 6: Create an app on Heroku
When you want to create an app with the following command, it's important that you're sure that you are in the right directory. I work in VScode with a build-in terminal. 
```
$ Heroku create
```
Heroku generates a random name

#### Step 7: Deploy your code
```
git push heroku main
```
My application is still a work in progress but it's live at : https://fast-peak-37231.herokuapp.com/

### Sources
Heroku. (z.d.). Getting Started on Heroku with Node.js | Heroku Dev Center. Geraadpleegd op 21 juni 2021, van https://devcenter.heroku.com/articles/getting-started-with-nodejsHeroku node.js app crashing.    

(2016, 25 oktober). Geraadpleegd op 21 juni 2021, van https://stackoverflow.com/questions/40231329/heroku-node-js-app-crashingHeroku “Process exited with status 137” node.js app.    

(2017, 2 mei). Geraadpleegd op 21 juni 2021, van https://stackoverflow.com/questions/43728830/heroku-process-exited-with-status-137-node-js-app