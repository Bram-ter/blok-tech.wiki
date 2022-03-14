# 🏁 Deployment

For deployment we could choose out of a couple of hosting platforms. Which of them being Heroku and DigitalOcean. Heroku got recommended by the teachers because that was the most easy one to understand while DigitalOcean was a more difficult and complex hosting platform.

I asked around a bit in class and most people said they were gonna use Heroku, so I was happy to join them and figure out how it works together. 

```
"scripts": {
    "test": "nodemon server.js",
    "prestart": "gulp",
    "start": "node server.js"
  },
```

For Heroku to work correctly I needed to add two extra lines of code to my `package.json`. A line to prestart my gulp, and a line to start the server.js with node. The installation went kinda smooth, and the only problem I ran into was an access right problem for my database. But that was because I didn’t set the access right correctly.
