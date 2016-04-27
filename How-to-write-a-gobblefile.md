To use Gobble, you have to create a build definition file called `gobblefile.js`. This is similar to a `Gruntfile.js` or a `Brocfile.js` or a `gulpfile.js` (or, if you're old-school, a `Makefile`).

Your gobblefile is a recipe for turning your ingredients (source files) into a delicious meal.

For this short document, we'll be referring to [this example project](https://github.com/gobblejs/gobble/tree/master/example). Follow the instructions on that page to clone the example, then delete (or rename) `gobblefile.js` - we'll be recreating it in this tutorial.


## Some terminology, before we start

When you create a build definition, what you're really creating is a [dependency graph](http://en.wikipedia.org/wiki/Dependency_graph), where all the *nodes* are directories of files on disk.

There are three types of node:

* **source nodes**, which represent the contents of an input folder (and monitor it for changes, if you're serving the project rather than just building it once)
* **transformer nodes**, which take an input node (of any type) and write files to an output directory
* **merger nodes**, which merge the contents of several input nodes


## Folder structure

Our example project looks like this:

```bash
example
|--node_modules
|--src
   |--js    # our JavaScript, which uses ES6 syntax and must be transpiled
      |--app.js
   |--root  # files that we just need to copy across
      |--gobble.mp3
      |--handturkey.png
      |--index.html
   |--styles  # styles to compile to CSS. main.scss imports other files
      |--animation.scss
      |--layout.scss
      |--main.scss
      |--mixins.scss
      |--typography.scss
|--gobblefile.js   # this is where your build definition file goes
|--package.json
|--README.md
```

Our task is to turn the contents of the `src` folder into an output folder that's ready for deployment - that means compiling our styles to CSS, and transpiling our JavaScript from ES6 to ES5.


## Copying files

First, we need to create a **source node** with the contents of `src/root`:

```js
// gobblefile.js
var gobble = require( 'gobble' );
module.exports = gobble( 'src/root' );
```

If you run the `gobble` command in your terminal (you must have [gobble-cli](https://github.com/gobblejs/gobble-cli) installed), the contents of that folder will be served to [localhost:4567](http://localhost:4567).

![](https://github.com/gobblejs/gobble/blob/master/wiki-resources/howto-step1.png)

Gobble is just taking the files from `src/root` and exposing them in localhost:4567, like:

![](https://github.com/gobblejs/gobble/blob/master/wiki-resources/howto-graph1.png)

In a browser, you should see some unstyled markup - if you check your browser's console, you'll see that it has tried and failed to load `main.css`. Let's fix that.


## Transforming files

We need to take the contents of `src/styles` and generate a `main.css` file. We'll do it the long way first, so you can see what's going on, then we'll do it the easy way.

Create a **transformer node** (we're going to get rid of `src/root` for this step - it'll come back in a moment):

```js
// gobblefile.js
var gobble = require( 'gobble' );

module.exports = gobble( 'src/styles' ).transform( compileSass, {
  src: 'main.scss',
  dest: 'main.css'
});

function compileSass ( inputdir, outputdir, options, callback ) {
  // code goes here!
}
```

Here, we're exporting a transformer node whose *input* is the source node (`src/styles`). Notice that you create dependency graphs by simply chaining nodes together with `.transform()` (and other methods, which you can learn about on the [API reference page](https://github.com/gobblejs/gobble/wiki/API-reference)).

We've also got a `compileSass` function. That function's job is to take the contents of `inputdir`, and write the result to `outputdir`, which Gobble creates for us. Once that's done, we call `callback()`. (In this case, `inputdir` is simply `'src/styles'` - for more complex builds, where we're transforming nodes *other* than source nodes, the `inputdir` will be the input node's `outputdir`.)

The heavy lifting is going to be done by [node-sass](https://github.com/sass/node-sass). Install it (`npm install node-sass`), then we can write our `compileSass` function:

```js
function compileSass ( inputdir, outputdir, options, callback ) {
  var sass = require( 'node-sass' ),
      fs = require( 'fs' ),
      path = require( 'path' );

  sass.render({
    // the input file will be 'src/styles/main.scss'
    file: path.join( inputdir, options.src ),

    // when node-sass returns the compiled CSS...
    success: function ( css ) {
      // ...we write it to '{outputdir}/main.css'
      var dest = path.join( outputdir, options.dest );
      fs.writeFile( dest, css, callback );
    },

    // if node-sass can't compile the SASS, tell Gobble
    error: callback
  });
}
```

Try running `gobble` now - in your browser, you'll see a directory view with a lone `main.css` file - that's the result of the transform node.

![](https://github.com/gobblejs/gobble/blob/master/wiki-resources/howto-graph2.png)

![](https://github.com/gobblejs/gobble/blob/master/wiki-resources/howto-step2.png)

Any time you change the `.scss` files, the source node will tell the transformer node that it needs to run the `compileSass` function again.


## An easier way

That wasn't too hard, but it could be much easier if we used a plugin instead of rolling our own `compileSass` function. Happily, [gobble-sass](https://github.com/gobblejs/gobble-sass) already exists.

As long as a plugin adheres to the `gobble-*` naming convention, we don't need to bother with `require()` and all that nonsense - Gobble will do it for us:

```js
// gobblefile.js
var gobble = require( 'gobble' );

module.exports = gobble( 'src/styles' ).transform( 'sass', {
  src: 'main.scss',
  dest: 'main.css'
});
```

It will even offer to install the gobble-sass plugin from npm, if it can't find it locally. Update your gobblefile, run `gobble`, and answer `y` when prompted to install the plugin.

![](https://github.com/gobblejs/gobble/blob/master/wiki-resources/howto-install.gif)


## Merging files

Great, so we're compiling SASS to CSS, and serving it live to a browser. But that's not much use by itself. We need to combine the output of the first step (creating a source node from `src/root`) and the second step (generating `main.css`).

We use the `gobble()` function again, but this time we use an array instead of a string:

```js
// gobblefile.js
var gobble = require( 'gobble' );

module.exports = gobble([
  gobble( 'src/root' ),
  gobble( 'src/styles' ).transform( 'sass', {
    src: 'main.scss',
    dest: 'main.css'
  })
]);
```

The merge node will join the files from the previous nodes, like so:

![](https://github.com/gobblejs/gobble/blob/master/wiki-resources/howto-graph3.png)

Run `gobble` now (if you're not already running it, that is - Gobble will monitor your gobblefile, and restart the build automatically when it changes). In your browser, you should see the styles being applied.

![](https://github.com/gobblejs/gobble/blob/master/wiki-resources/howto-step3.png)


## Final step - 'file transformations'

The SASS transformation is fairly complex - node-sass has to read your starting file (`main.scss`), find any `@import` directives, follow them, parse those files, see if *they* have any `@import` directives of their own, and do a whole load of transformation and optimisation before it delivers the result.

But a lot of transformations are much simpler - they just take an input file and generate an output file. We call these one-to-one transformations **file transformations** (as opposed to **directory transformations**), and they're a special case in Gobble because we can be efficient under the hood about when to call the transformer function.

Examples of file transformations include compiling templates, minifying source code, and transpiling from one language to another.

Our `src/js` folder contains some JavaScript that makes the turkey logo interactive. It uses [arrow functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions), which are a really convenient syntax for declaring anonymous functions. A lot of browsers don't support them yet (they're a feature of ES6, the next version of JavaScript), so we need to 'transpile' our code to ES5 before serving it to a browser. There are [a few different transpilers](https://github.com/addyosmani/es6-tools#transpilers); we'll be using [es6-transpiler](https://github.com/termi/es6-transpiler).

Writing a map transformation couldn't be easier:

```js
transpiled = gobble( 'src/js' ).transform( function ( code, options ) {
  var result = transpileCodeSomehow( code );
  return result;
});
```

You never need to worry about when the transformation needs to take place, or whether the input file has actually changed - Gobble takes care of that for you. For more detail on how to write plugins (both map transformations and regular transformations), see [[Writing plugins]].

For now, we'll just use the [gobble-es6-transpiler](https://github.com/gobblejs/gobble-es6-transpiler) plugin. Your final gobblefile should look something like this:

```js
// gobblefile.js
var gobble = require( 'gobble' );
module.exports = gobble([
  gobble( 'src/root' ),
  gobble( 'src/styles' ).transform( 'sass', {
    src: 'main.scss',
    dest: 'main.css'
  }),
  gobble( 'src/js' ).transform( 'es6-transpiler' )
]);
```

Now the SCSS files are transformed in a specific way, the Javascript files in another way, and the static files just copied:

![](https://github.com/gobblejs/gobble/blob/master/wiki-resources/howto-graph4.png)

In your browser, click on the turkey. It should gobble!
