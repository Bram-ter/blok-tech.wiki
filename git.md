# 🤖 Version Control

For version control we used Git and GitHub. At my internship I’ve used bitbucket so I’m somewhat known with version control. I did not use it for this project but I have always worked with a development branch and a master branch. Updates to websites in development would be pushed onto that branch, and if the update was approved on the staging environment it could be pushed to live, on the master branch.

Since this project would not be live (on Heroku later maybe) I did not create an additional branch. 

## Gitignore

For this project I made a .gitignore. In this file I put files I didn’t want to push to my GitHub. Like my node_modules for example or my .env with super secret database login stuff.

Below you can find a list of the files I put into my .gitignore

```
node_modules/
.DS_Store
**/.DS_Store
.env
```
