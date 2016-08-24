# Development Resources

- Development tools
    - [Browserify](http://browserify.org/)
    - [Babel · The compiler for writing next generation JavaScript](https://babeljs.io/)
- NPM, Node, Browserify, project structure
    - [Using npm on the client side](http://dontkry.com/posts/code/using-npm-on-the-client-side.html)
    - [Book of Modern frontend tooling](http://tooling.github.io/book-of-modern-frontend-tooling/dependency-management/webpack/getting-started.html) I got the main idea for project folder tree from this article.
    - [Starting the frameworkless JS project](http://codeofrob.com/entries/starting-the-frameworkless-js-project.html)
    - [Using browserify and watchify to improve your client\-side\-javascript workflow — /var/](https://spapas.github.io/2015/05/27/using-browserify-watchify/) Great explanation of browserify, uglify pipeline.
    - [NPM is an amazing build tool \| Lucas Reis' Blog](http://lucasmreis.github.io/blog/npm-is-an-amazing-build-tool/) Information about browserification of html and css files too.
    - Random wisdom:
        - Babel needs a preset to be installed `npm install --save-dev babel-preset-es2015`
        - [uglify\-js](https://www.npmjs.com/package/uglify-js) can't process es6. In release build the order of node development scripts should be `browserify > babel > uglify`.
        - .babelrc is not working when babel is piped in between. Instead use `--presets es2015` option.

## Misc

- [ECMAScript 6 in WebStorm: Transpiling \| WebStorm Blog](https://blog.jetbrains.com/webstorm/2015/05/ecmascript-6-in-webstorm-transpiling/) File Watcher, Babel stuff for Pycharm.


[[Old Home]]