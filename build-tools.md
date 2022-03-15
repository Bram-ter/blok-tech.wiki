# 🧱 Build Tools

Because I was using a lot of different loose css files, I wanted to use a build tool to make them all into a single compact file. For this I used gulp, I have very little experience with it because of my internship. This was quite some time ago so I forgot most of it.

## Requiring modules

To make my Gulpfile work I used the following NPM modules:

```
const gulp = require('gulp');
const concat = require('gulp-concat');
const nodemon = require('gulp-nodemon')
const cleanCSS = require('gulp-clean-css');
const autoprefixer = require('gulp-autoprefixer');
```

**gulp:** makes you able to use various gulp commands like `gulp.task` into the gulpfile. 

**gulp-concat:** & **gulp-clean-css:** I asked Robbert about being able to make a minified css file (style.min.css) and he said I could do it with this plugin. In this case it takes all the css files in a directory, and merges them together into an ugly style.min.css file. Which I could use to load in on a live version of my website and reduce loading times significantly. 

**gulp-nodemon:** makes nodemon work with gulp tasks, in my case it didn’t tho :/

**gulp-autoprefixer:** I also added gulp autoprefixer to my project. This made it so that if the css file got minified, it would also add the vendor prefixes so it would be compatible styling in most browsers.

## Watching for changes

```
gulp.task('watch', () => (
    gulp.watch('./public/styles/*.css', gulp.parallel('css')),
    gulp.watch('server.js', gulp.parallel('js'))
))
```
This task is for watching changes on the files. The first line is to target all the css files. I had one problem that I didn’t really know how to fix. 

I wanted to also watch my server.js for changes. I tried to implement this but my nodemon didn’t update when I would update a js file. I tried changing `gulp.series` to `gulp.parallel` because the stackoverflow thread in the sources told me to, but that did not do anything. So I just decided to leave it for now.

## Sources

- [gulp-nodemon](https://stackoverflow.com/questions/54412367/gulp-gulp-nodemon-nodemon-never-starts)
- [vendor-prefixes](https://developer.mozilla.org/en-US/docs/Glossary/Vendor_Prefix)