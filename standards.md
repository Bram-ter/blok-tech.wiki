# 👍 Coding Standards

For this project I tried to use some standards to make my code as clear as possible. 

## Comments

If I was writing big pieces of code, I always tried to put a comment above it. This was to not forget what that piece of code, but also for other people that would be reading my code. I also like it when every JavaScript code has a comment, that makes it look pleasant for me.

## File and folder naming

I always try to avoid using spaces and uppercase in my folder names. If I need a space, I try to put a `_` or `-` between words to indicate spaces. This makes it easy to address these filenames in the code and it does prevent getting random `&` between words. 

## EJS components

With this project I tried to give every page the same `<head>` and `<footer>`. I did this by loading in the same components into my pages. With this I could easily change my content this way, without having to write the same code over and over again.

```
<%- include ("./partials/head.ejs") %>

<%- include ("./partials/footer.ejs") %>
```

## One class per page

I did the same as I did with the earlier frontend courses, I made one class per page on the bodies where I did all the styling from. This way it was clear which page was getting styled, and I could do all the styling with just a single class per page.
 
## Formatting

By formatting my code with beautify, I could easily see which element was nested in which. Which made looking at the code a whole lot more clear.