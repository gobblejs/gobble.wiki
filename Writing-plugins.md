**This documentation is a work in progress...**

There are two types of Gobble plugin - **directory transformers** and **file transformers**. When you're writing a build definition (a.k.a. a [gobblefile](How to write a gobblefile)), you use both types of plugin the same way - with the `node.transform()` method:

```js
var gobble = require( 'gobble' );

var sourceNode = gobble( 'path/to/files' );
module.exports = sourceNode.transform( myPlugin, options );
```

In both cases, the plugin is simply a function. Gobble distinguishes between directory transformers and file transformers based on how many arguments the function takes.


## Directory transformers

Directory transformers are those which take a set of files and produce one or more output files. The [gobble-concat](https://github.com/gobblejs/gobble-concat) is an example - it takes a folder of files and concatenates them into a single output file.

The function must take five arguments:

```js
function myPlugin ( inputdir, outputdir, options, callback, errback ) {
  /*
    - `inputdir` is the path to a directory containing the
      output from the input node (which is `sourceNode`
      in this example)

    - `outputdir` is the path to a directory that this plugin
      must write files to (i.e. the `inputdir` for any
      subsequent transformation)

    - `options` is an object. it is shallow-cloned from the
      user-supplied options object (if none is supplied, it
      will be created as `{}`), so you can modify it safely

    - `callback` must be called once the files have been
      written
   
    - `errback` must be called, preferably with an error
      object or a string describing the error, if something
      goes wrong. This will abort the build.
  */
}
```

*Note: this API is not yet set in stone. In particular, there's an [open question as to whether it makes sense to have both `callback` and `errback`](https://github.com/gobblejs/gobble/issues/5)*