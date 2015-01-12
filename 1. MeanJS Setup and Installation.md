
## 1. Preparation



> **1. Prepare CLI: powershell (or win command promt)**

> **2. Install the following: phython, node.js, git, IDE (Webstorm or Sublime text)**



***

**Note**

When installing git, remember to choose "Run Git from the Windows Command Prompt" on "Adjusting your PATH environment".

![](https://www.evernote.com/shard/s447/sh/2b04073d-bdaa-4445-a739-ee1a37a3b607/c5eb6a85f968a63f/res/efedd708-5fd9-45ca-b301-03fd71f83db2.png?resizeSmall&width=832)

***



## 2. Install NodeJS components GLOBALLY using npm


> **1. In your CLI, run the following commands**


```
$ npm install -g bower
```

```
$ npm install -g grunt-cli
```

```
$ npm install -g yo 
```

```
$ npm install -g generator-meanjs
```


***

**Quick npm tips** 

* npm: Node’s package manaer (packag manager for server-side)
* $: means the code will go into command line, so when type ignore.
* intall ( you can use "update" instead of "install" when there is already existing itallation)
* -g: global

**What's installed on this step**

bower: package manager for client side activity like angular

grunt: task runner

yo: scaffolding tool, input and pre-filling parts of your app based on your preferences (install app files on locally? )

meanjs generator: code generator that will be used by Yo to create meanjs app.


**Note** 

Remember to run your command line utility as ADMINISTRATOR when excuting codes.

***



## 3. Install MeanJS LOCALLY using YO and Create MEAN App


> **1. In your CLI, locate your project folder**

```
$ cd C:\Users\Chie\Documents\MEAN\starterMEAN
```

> **2. Install meanjs by YO in the location above by running**

```
$ yo meanjs
```

> **3. Make sure that your project folder has the folder structure like below**

![](https://www.evernote.com/shard/s447/sh/2b04073d-bdaa-4445-a739-ee1a37a3b607/c5eb6a85f968a63f/res/364e6fe9-07ef-45a5-88c6-eec2e1b34472.png?resizeSmall&width=832)

**Note**

If you fail to see those folders and files, especially when lacking public/lib folder, go back to "Note" on "1. Preparation" or run one of the followings:


```
$ npm cache clean
```

```
$ npm update
```

```
$ bower update
```



## 4. Hook up Database to App using Grunt


> **1. Signup and login to one of the following MongoDB Services:**

* [MongoLab](https://mongolab.com/) : has a free plan

* [Compose](https://www.compose.io/) (previously MongoHQ) : $8/m at minimum

* MongoDirector

> **2. In database, create database**

> **3. Create database user and password**

> **4. Find database url and copy it**

> **5. Configure your database setting on your app**

In your project folder, find config/env/development.js and the following lines (around line 4), replace db value with your database url and your database username/password with <dbuser>/<dbpassword>.

```
module.exports = {
     db: 'mongodb://localhost/starterapp-dev',
```


![](https://www.evernote.com/shard/s447/sh/2b04073d-bdaa-4445-a739-ee1a37a3b607/c5eb6a85f968a63f/res/95002dcc-1891-46db-96f6-91ce8ae9804f.png?resizeSmall&width=832)


![](https://www.evernote.com/shard/s447/sh/2b04073d-bdaa-4445-a739-ee1a37a3b607/c5eb6a85f968a63f/res/5f246eb3-1214-4667-a1f6-ca353761982a/Image.png?resizeSmall&width=832)


## 5. It's Ready to Run Your App using grunt


> **Execute grunt in your command liner.**

```
$ grunt
```


## 6. Done! 


Check app landing page on http://localhost:3000 on your browser!


![](https://www.evernote.com/shard/s447/sh/2b04073d-bdaa-4445-a739-ee1a37a3b607/c5eb6a85f968a63f/res/4b5f1e8f-65f8-4d64-ad23-22318b9ebf19.png?resizeSmall&width=832)


## 0. After Installation


Every time you want to start your app development, 

> **Locate your project folder and run grunt**


```
$ cd C:\Users\Chie\Documents\MEAN\starterMEAN
```

```
$ grunt
```


> **Go to http://localhost:3000 on your browser**

That's it!