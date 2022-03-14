# Build Tools

Because I was using a lot of different loose css files, I wanted to use a build tool to make them all into a single compact file. For this I used gulp I have used gulp before at my internship, and have seen some gulp files for projects. This of course has been a long time ago so I forgot how to use it mostly. 

To make my Gulpfile work I used the following NPM modules:

```
const gulp = require('gulp');
const concat = require('gulp-concat');
const nodemon = require('gulp-nodemon')
const cleanCSS = require('gulp-clean-css');
const autoprefixer = require('gulp-autoprefixer');
```

**gulp:** makes you able to use various gulp commands like `gulp.task` into the gulpfile. 

**gulp-concat:** I didn’t really understand what it did at first.

**gulp-nodemon:** makes nodemon work with gulp tasks.

**gulp-clean-css:**  I asked Robbert about being able to make a minified css file (style.min.css) and he said I could do it with this plugin.

**gulp-autoprefixer:** I also added gulp autoprefixer to my project. This made it so that if the css file got minified, it would also add the vendor prefixes so it would be compatible styling in most browsers.


## Sources

https://developer.mozilla.org/en-US/docs/Glossary/Vendor_Prefix