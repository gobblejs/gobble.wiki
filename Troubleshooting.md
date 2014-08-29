## map() vs transform()

You might see an error like this:

```
Wrong function length - did you mean to use tree.map()
instead of tree.transform()?
```

When you call `node.transform(transformer, options)`, the `transformer` function gets called with five arguments - `inputdir`, `outputdir`, `options`, `callback` and `errback`, with `callback` being a function that you must call once the transformation is complete. That's because gobble doesn't actually do the transformation, the transformer does - in other words, it reads files from `inputdir` and writes them to `outputdir`. This allows for complex transformations where there isn't necessarily a one-to-one mapping between input and output files.

But for some transformations, a one-to-one mapping is *exactly* what you want - think of CoffeeScript, or template compilation. In these situations, managing the reading and writing of files is unnecessary. Instead, gobble can take care of it, and you can just do `node.map(fn, options)`, where `fn` is a function that takes two arguments - the contents of an input file, and the `options` object - and returns the contents of the output file.

If you get the two mixed up, gobble will detect it (by checking the number of arguments the function expects) and print a warning to the console.