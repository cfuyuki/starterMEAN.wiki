The content of this repo is based on BOSSABLE's tutorial for meanjs stack application. ( [BOSSABLE.com Tutorial] (http://www.bossable.com/303/install-mean-stack/) day #0-1 )

http://www.evernote.com/l/Ab8rBAc9vapERac57ho3o7YHxetqhflopj8/


## 1. Preparation

-Windows command utility: powershell (or command promt)

-install the following: phython, node.js, git, IDE (Webstorm or Sublime text)

--------------------------------------------------------------------------------------
**Attention**:
When installing git, remember to choose "Run Git from the Windows Command Prompt" on "Adjusting your PATH environment".

![](https://www.evernote.com/shard/s447/sh/2b04073d-bdaa-4445-a739-ee1a37a3b607/c5eb6a85f968a63f/res/efedd708-5fd9-45ca-b301-03fd71f83db2.png?resizeSmall&width=832)


# 2. Install NodeJS components GLOBALLY using npm

--------------------------------------------------------------------------------------
*Note:
Remember to run your command line utility as ADMINISTRATOR when excuting codes.
--------------------------------------------------------------------------------------


*definition of syntax
npm: Node’s package manaer (packag manager for server side)
$: means the code will go into command line, so when type ignore.
intall ( you can use "update" instead of "install" when there is already existing itallation)
-g: global

*what's installed on this step: 
bower: package manager for client side activity like angular
grunt: task runner
yo: scaffolding tool, input and pre-filling parts of your app based on your preferences (install app files on locally? )
meanjs generator: code generator that will be used by Yo to create meanjs app.

`$ npm install -g bower`

`$ npm install -g grunt-cli`

`$ npm install -g yo `

`$ npm install -g generator-meanjs `


