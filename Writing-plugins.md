**This documentation is a work in progress...**

There are two types of Gobble plugin - **directory transformers** and **file transformers**. When you're writing a build definition (a.k.a. a [gobblefile](How to write a gobblefile)), you use both types of plugin the same way - with the `node.transform()` method:

```js
var gobble = require( 'gobble' );

module.exports = gobble( 'path/to/files' )
  .transform( myPlugin, options );
```

In both cases, the plugin is simply a function. Gobble distinguishes between directory transformers and file transformers based on how many arguments the function takes.


## Directory transformers

Directory transformers are those which take a set of files and produce one or more output files. The [gobble-concat](https://github.com/gobblejs/gobble-concat) is an example - it takes a folder of files and concatenates them into a single output file.

The function must take five arguments:

```js
function myPlugin ( inputdir, outputdir, options, callback, errback ) {
  /*
    inputdir is a folder containing files generated
    by the input node
  */
}
```