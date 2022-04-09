# 🧱 Templating

For this project we had to use a combination of a templating engine and HTML code to create the frontend of our app. Since we used Express for the backend, the teachers recommended the use of an templating engine that could work together with Express. They recommended us 3 templating engines.

**EJS**
- [EJS](https://ejs.co/#install)

**Handlebars**
- [Handlebars](https://handlebarsjs.com/guide/)

**Pug**
- [Pug](https://pugjs.org/api/getting-started.html)

At my internship I have used templating engines before. Because they had an own Wordpress theme there, we also used a templating engine called Twig.

**Twig**
- [Twig](https://twig.symfony.com/)

```
<link rel="icon" href="{{ site.theme.link }}/assets/icons/favicon.ico" type="image/x-icon">
```

The code above is written in html + twig and if you look at it, it looks a lot like Handlebars. 

Even though the syntax of Handlebars looks a lot like that of Twig, I chose for EJS. While looking at the different templating engines, that of EJS looked the most interesting to me. I don't really have any further motivation, I just heard that there were more tutorials available for EJS and I think that may come in handy if I ever get stuck. And I also saw Yara struggling with getting Handlebars to work so that was also a motivation to choose EJS over Handlebars.

![My EJS page](./img/ejspage.png)
