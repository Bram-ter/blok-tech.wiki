# 💾 Database

For this project we had to work with a database for backend. I had never worked before with a database so I was kinda thrown into the deep end. 

## MongoDB

We got recommended to work with mongoDB and so I did. I made a database structure with my input form. The user would fill in data, and the form would print it’s contents to the database with the following structure

```
let addPerson = {
    slug: slug(req.body.name),
    name: req.body.name,
    selecthobby: req.body.selecthobby,
    region: req.body.region,
    age: req.body.age,
  };
```
With the structure above I would print the following data to my database: A name, selected hobby, the region of the user and his/her age. 

## Express and server.js

We had to put this format into a `server.js` this was our local server which I ran with express. 

With express we could do and load a lot of stuff, like making routes for your pages. For example take my 404 page route or a page with a form on it.

```
/* If no routes give response, show 404 Page */
app.use((req, res, next) => {
  res.status(404).render("404", {
    pageTitle: "404",
  })
})

/* Get form */
app.get("/userform", (req, res) => {
  res.render("userform", {
    pageTitle: "Fill in information",
  })
})
```

## Some of the syntax I used

### Bodyparser

- `bodyParser = require('body-parser');` requiring it in my server.js made me able to call for things like `req.body` or `req.params`.

### Slug

- `slug = require('slug');` slugifies strings, you can change spaces to `_` for example.

### Express

- `res.render` renders the page.
- `req` makes you able to use req and body string.
- `res` represents the HTTP response the express app sends.

### MongoDB

`db.collection(“db_name”)` this is how you mention the database and say you want something to do with the data from the database.

`db.collection.findOne()` find one thing, like an `ObjectId` from the database.

`db.collection.insertOne()` insert something like an array into the database, I printed the output of my form to the database for instance. 

## Sources 

- [Express explanation](https://www.freecodecamp.org/news/express-explained-with-examples-installation-routing-middleware-and-more)
- [MongoDB documentation](https://docs.mongodb.com/)