This page exists to document the various errors that gobble emits if it encounters problems. When gobble creates an error, it inherits from `GobbleError` (defined [here](https://github.com/gobblejs/gobble/blob/master/lib/utils/GobbleError.js)) - these errors have a `code` property which is one of those listed below, and a `name` property which is `'GobbleError'`.

These error codes can be used by external modules, such as gobble-cli, but are subject to change.

*page is under construction...*

<table>
  <tr><th>code</th><th>description</th><th>additional properties</tr>
  <tr>
    <td>TRANSFORMATION_FAILED</td>
    <td>An error occurred while executing a transformation</td>
    <td>
      <ul>
        <li><code>id</code> - the ID of the node</li>
        <li><code>original</code> - the original error</li>
        <li><code>filename</code> - the file that caused the error, if known</li>
        <li><code>line</code> - the line containing the error, if known</li>
        <li><code>column</code> - the column where the error begins, if known</li>
      </ul>
    </td>
  </tr>

  <tr>
    <td>PLUGIN_NOT_FOUND</td>
    <td>A plugin referenced by a string (e.g. <code>node.transform('foo')<code>) could not be loaded</td>
    <td>
      <ul>
        <li><code>plugin</code> - the name of the plugin (without <code>gobble-</code> prefix)</li>
      </ul>
    </td>
  </tr>
</table>