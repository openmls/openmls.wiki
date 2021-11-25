![](https://img.shields.io/badge/status-wip-orange.svg?style=for-the-badge)

OpenMLS is in the process of transitioning to a style that attempts to never
`panic`, but instead throw a dedicated `LibraryError` if an unrecoverable error
occurs that is due to a bug in the implementation. The progress of this
endeavour is tracked in issue
[#261](https://github.com/openmls/openmls/issues/261).

Every module that adopts this strategy should have the following paragraph in
its module documentation.

```rust
//! ### Don't Panic!
//!
//! Functions in this module should never panic. However, if there is a bug in
//! the implementation, a function will return an unrecoverable `LibraryError`.
//! This means that some functions that are not expected to fail and throw an
//! error, will still return a `Result` since they may throw a `LibraryError`.
```

Similarly, functions that can throw a `LibraryError` should indicate this in
their function docs. For example, the following function would not ordinarily
throw an error, but might throw a `LibraryError`.

```rust
/// Return a vector of leaves sorted according to their position in the tree
/// from left to right. This function should not fail and only returns a
/// `Result`, because it might throw a
/// [LibraryError](ABinaryTreeError::LibraryError).
```

The doc string of the corresponding `LibraryError` should indicate that it is
indeed only thrown when there is an implementation bug.

```rust
// As part of the error enum defined using the `implement_error!` macro.
LibraryError = "An unrecoverable error has occurred due to a bug in the implementation.",
```

In some cases, functions can call other functions that might throw non-library
errors depending on their inputs. If, due to the inputs chosen in the
higher-level function, this should not be the case (and one might be tempted to
`unwrap`), the function should instead propagate the error and document this in
the function documentation. For example as follows.

```rust
/// Returns references to the leaves of the diff in order from left to
/// right. This function should not throw an error. However, it might throw
/// an `OutOfBounds` error if there is a bug in the implementation.
```

Wherever a `LibraryError` is used in the code, e.g. in place of an `unwrap`, it
should be preceded by a comment explaining why this error should never be
returned at this position. As an example, consider the following function.

```rust
/// Returns a vector containing the nodes of the tree in-order, i.e. in the
/// array representation of the diff. This function should not fail and only
/// returns a `Result`, because it might throw a
/// [LibraryError](ABinaryTreeError::LibraryError).
pub(crate) fn export_nodes(&self) -> Result<Vec<T>, ABinaryTreeDiffError> {
    let mut nodes = Vec::new();
    for node_index in 0..self.size() {
        let node = self
            .node_by_index(node_index)
            // Every node index within size() should point to a node in the
            // diff.
            .ok_or(ABinaryTreeDiffError::LibraryError)?;
        nodes.push(node.clone());
    }
    Ok(nodes)
}
```
