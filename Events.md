This page exists to document the various events that are emitted by gobble nodes. This is primarily for internal use, and subject to change.

*under construction...*

### invalidated

This is emitted by `Source` nodes when files change. Event handlers receive an array of `changes`, where each member is an object with `type` property (one of `add`, `change`, `unlink`) and a `path` property.

