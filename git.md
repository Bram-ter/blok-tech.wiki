# 🤖 Version Control

For version control we used Git and GitHub. At my internship I’ve used bitbucket so I’m somewhat known with version control. I did not use it for this project but I have always worked with a development branch and a master branch. Updates to websites in development would be pushed onto that branch, and if the update was approved on the staging environment it could be pushed to live, on the master branch.

Since this project was not live immediately I did not bother making another brand other than master. If I had known form the start we were going to put it on Heroku, I would’ve maybe made an additional development branch.

## Git commands I used a lot

`git init` Type to start a git project in a folder.

`git clone` Clone a remote repository from github to a directory on your local pc.

`git add .` or `git add --all` Add all the changed files to your pushlist. Both commands are ok to use, though I prefer --all.

`git commit -m "commit message"` Type a message to send with your update to a branch. Don't type a whole essay, just a short and sweet message will be the most clear.

`git push` Push your changes to the branch in github you are currently working on. It is recommended to type a commit message before doing this so colleagues can see what you changed.

`git status` See the current changelog of your files. See if there are files you are missing or are changed in your terminal. 

`git pull` If there are remote changes you have not local, get these changes to your local project with this command. This is primarily useful if you work in environments where colleagues change repositories when working on things like updates. Since you can't work on all updates your local repos get outdated, with this command you can get up to date again if you are working on an update.

`git remote add` add a remote git project to your local folder. This is so you can push to that project on github. One time I had to change my folder structure and then I used this to link my project again.  

## Gitignore

For this project I made a .gitignore. In this file I put files I didn’t want to push to my GitHub. Like my node_modules for example or my .env with super secret database login stuff.

Below you can find a list of the files I put into my .gitignore

```
node_modules/
.DS_Store
**/.DS_Store
.env
```
