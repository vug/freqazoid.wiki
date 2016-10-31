# Deploy to GitHub Pages

To deploy to GitHub Pages run `npm run deploy`. It uses the small useful script [L33T\-KR3W/push\-dir: Push the contents of a directory to a remote branch](https://github.com/L33T-KR3W/push-dir).

# Road Map
- Work on system design. How to separate different functionalities into different classes etc.
- Have an oscilloscope class
- Have a spectrogram class
- .
- For pitch tracker visualization: Start from right side. Shift towards left with each new window.

## Done
- Trigger based on zero-crossing
- Try Google's material view css and materialize and bootstrap material design
- Import Web Audio API
- Get sound via microphone. `navigator.getUserMedia()`
- Play that sound
- Look at [AnalyserNode \- Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/AnalyserNode). I guess that's the way of having a buffer to visualize and do FFT etc.

# Development Resources

- Examples
    - [Audio Visualisation with the Web Audio API](http://fourthof5.com/audio-visualisation-with-the-web-audio-api)
    - [Web Audio tuner \- Microsoft Edge Development](https://developer.microsoft.com/en-us/microsoft-edge/testdrive/demos/webaudiotuner/)
    - [Record, Play, Download Microphone Sound With HTML5 \- Subin's Blog](http://subinsb.com/html5-record-mic-voice)
    - [Microphone \- Microsoft Edge Development](https://developer.microsoft.com/en-us/microsoft-edge/testdrive/demos/microphone/) !
        - [Demos/microphone at master · MicrosoftEdge/Demos](https://github.com/MicrosoftEdge/Demos/tree/master/microphone)
- Web Audio API (WAA)
    - [Web Audio API \- Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API)
    - [Web Audio API](https://webaudio.github.io/web-audio-api/) (W3C Editor's Draft)
- CSS
    - [Material Design Lite](https://getmdl.io/)
        - [MEYVN\-digital/mdl\-selectfield: Material Design Lite selectfield component \(https://github\.com/google/material\-design\-lite\)](https://github.com/MEYVN-digital/mdl-selectfield)
        - [CreativeIT/getmdl\-select: Select for material\-design\-lite](https://github.com/CreativeIT/getmdl-select)
    - [Documentation \- Materialize](http://materializecss.com/)
    - [Material Design for Bootstrap](http://fezvrasta.github.io/bootstrap-material-design/)
    - .
    - [Metro UI CSS \- The front\-end framework for developing projects on the web in Windows Metro Style](http://metroui.org.ua/) Microsoft's style
    - [Welcome \- Polymer 1\.0](https://docs-05-dot-polymer-project.appspot.com/1.0/) Google's advanced component framework
    - [HTML KickStart HTML Elements & Documentation](http://www.99lime.com/elements/)
    - [Pure](http://purecss.io/)
    - .
    - [Comparison between Bootstrap and Material Design frameworks \- User Experience Stack Exchange](http://ux.stackexchange.com/questions/78450/comparison-between-bootstrap-and-material-design-frameworks)
- Development tools
    - [Browserify](http://browserify.org/)
    - [Babel · The compiler for writing next generation JavaScript](https://babeljs.io/)
- NPM, Node, Browserify, project structure
    - [Using npm on the client side](http://dontkry.com/posts/code/using-npm-on-the-client-side.html)
    - [Book of Modern frontend tooling](http://tooling.github.io/book-of-modern-frontend-tooling/dependency-management/webpack/getting-started.html) I got the main idea for project folder tree from this article.
    - [Starting the frameworkless JS project](http://codeofrob.com/entries/starting-the-frameworkless-js-project.html)
    - [Using browserify and watchify to improve your client\-side\-javascript workflow — /var/](https://spapas.github.io/2015/05/27/using-browserify-watchify/) Great explanation of browserify, uglify pipeline.
    - [NPM is an amazing build tool \| Lucas Reis' Blog](http://lucasmreis.github.io/blog/npm-is-an-amazing-build-tool/) Information about browserification of html and css files too.

## Random wisdom:
    - Babel needs a preset to be installed `npm install --save-dev babel-preset-es2015`
    - [uglify\-js](https://www.npmjs.com/package/uglify-js) can't process es6. In release build the order of node development scripts should be `browserify > babel > uglify`.
    - .babelrc is not working when babel is piped in between. Instead use `--presets es2015` option.
    - When using watchify if you want to have some global variables in browser's developer console use `global` keyword(?) `global.global_variable_name = a_variable;`.
    - [Material Design Lite](https://getmdl.io/styles/index.html) Font sizes for headers
    - [kirupa\.com \- Resizing the HTML Canvas Element](https://www.kirupa.com/html5/resizing_html_canvas_element.htm)
    - Deploy to `gh-pages` from a `dist` folder on the master branch. Useful for use with [yeoman](http://yeoman.io). https://gist.github.com/cobyism/4730490
    - [L33T\-KR3W/push\-dir: Push the contents of a directory to a remote branch](https://github.com/L33T-KR3W/push-dir)

## Misc

- [ECMAScript 6 in WebStorm: Transpiling \| WebStorm Blog](https://blog.jetbrains.com/webstorm/2015/05/ecmascript-6-in-webstorm-transpiling/) File Watcher, Babel stuff for Pycharm.
- [for\.\.\.in \- JavaScript \| MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for...in)
- [Boolean \- JavaScript \| MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)
- [Google JavaScript Style Guide](https://google.github.io/styleguide/javascriptguide.xml#Strings)
- [Canvas API \- Web APIs \| MDN](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)

[[Old Home]]