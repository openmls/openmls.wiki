# Ideas for an API structure of OpenMLS

![API Structure](./static/openmls-apis.svg)

## TreeKEM

If the KeyStore has the capability to store leaf KeyPackageBundles and node
private keys, we can get rid of the `PrivateTreeKem` instead pass in a
`KeyStore` reference and use the public values to look up the private values in
the `KeyStore`.

```rust
struct TreeKem {
    public: PublicTreeKem,
    // TODO (FK): drop in favour of the key store.
    private: PrivateTreeKem,
}
```

```rust
struct PublicTreeKem {
    /// Who am I in the tree? Could be a `LeafIndex`.
    identity: Identity,
    /// The tree. Blank nodes are represented by None.
    nodes: BinaryTree<Option<Node>>,
}
```

```rust
struct PrivateTreeKem {
    key_package_bundle: KeyPackageBundle,
    path_keys: Vec<HpkePrivateKey>,
}
```

### Diffs

All functions that would result in a change to the tree return a diff instead.
Diffs exist for the private and the public parts of the tree. The implementation
details of the diff will probably depend on the underlying binary tree.

```rust
struct PublicTreeKemDiff {
    /// When merging, the node with the first tuple entry is overridden with the
    /// second tuple entry.
    nodes: Vec<(NodeIndex,Option<Node>)>,
}
```

```rust
struct PrivateTreeKemDiff {
    /// Only present if own leaf was updated.
    option_kp_bundle: Option<KeyPackageBundle>,
    /// Not sure if this should be Option or potentially just an empty string.
    /// Only present if path was included.
    option_commit_secret: Option<CommitSecret>,
    /// This should be used to override values of the existing path_keys entry-by-entry.
    path_keys: Vec<HpkePrivateKey>,
}
```

```rust
struct TreeKemDiff {
    public: PublicTreeKemDiff,
    private: PrivateTreeKemDiff,
}
```

Diffs can be merged into one-another and into an existing `TreeKem` instance. In
both cases, the input diff overrides data on the existing
`TreeKem`/`TreeKemDiff`.

An alternative to this approach would be to keep diffs as a vector and only
collaps them when merging.

```rust
impl TreeKemDiff {
    /// Merge this TreeKemDiff with the input TreeKemDiff. If the diffs disagree,
    /// the input diff has priority.
    fn merge(&mut self, TreeKemDiff) -> Result<(), TreeKemDiffError> {}
}

```

### TreeKEM API

```rust
impl TreeKem {
    /// Create an `UpdatePath`. If no `KeyPackageBundle` is given, generate a
    /// fresh one based on the existing one.
    fn create_update(&self, impl Into<Option<KeyPackageBundle>>) -> Result<UpdatePath, TreeKemError> {}

    /// Process an Update to the tree. A `KeyPackageBundle` needs to be included
    /// if the own leaf is updated.
    fn process_update(&self, UpdatePath, impl Into<Option<KeyPackageBundle>>) -> Result<TreeKemDiff, TreeKemError> {}

    /// Adds a `KeyPackge` to the tree either by filling a blank leaf or by
    /// creating a new leaf.
    fn add(&self, KeyPackage) -> Result<TreeKemDiff, TreeKemError> {}

    /// Remove a group member by blanking the target leaf and its direct path.
    fn remove(&self, LeafIndex) -> Result<TreeKemDiff, TreeKemError> {}

    /// Merge the changes contained in a `TreeKemDiff` into the `TreeKem`.
    fn merge_diff(&mut self, diff: TreeKemDiff) -> Result<(), TreeKemError> {}
}
```

## TreeSync

For the computation of ParentHashes and TreeHash, TreeSync requires much of the
information that's already kept by TreeKEM. From the standpoint of memory
optimization, it would thus make sense to perform all operations on the
`TreeKem` data structure. On the other hand, it might be a performance
improvement to keep a structure around that contains the hash values of nodes or
the encoded structures from which the hashes are computed (key packages
specifically).

```rust
struct SyncLeafNode {
    encoded_kp: Vec<u8>,
    signature: Vec<u8>,
    signature_key: SignaturePublicKey,
    parent_hash: Vec<u8>,
    tree_hash: Vec<u8>,
}

struct SyncParentNode {
    parent_hash: Vec<u8>,
    /// Tree hash of the node (not the whole tree).
    tree_hash: Vec<u8>,
}

enum SyncNode {
    LeafNode(SyncLeafNode),
    ParentNode(SyncParentNode),
}
```

### TreeSyncDiffs

A `TreeSyncDiff` can be computed from a `PublicTreeKemDiff`.

```rust
struct TreeSyncDiff {
    nodes: Vec<(NodeIndex,Option<SyncNode>)>,
}
```

### TreeSync API

```rust
struct TreeSync {
    /// The tree. Blank nodes are represented by None.
    nodes: BinaryTree<Option<SyncNode>>,
}

impl TreeSync {
    /// Build a new `TreeSync` instance from a `PublicTreeKem` instance.
    fn from_public_tree_kem(&public_tree_kem: PublicTreeKem) -> Self {}

    /// Compute the tree hash.
    fn tree_hash(&self) -> Vec<u8> {}

    /// Verify the parent hash of every parent node.
    fn verify_parent_hashes -> Result<(), TreeSyncError> {}

    /// Verify the parent hashes of the tree that would result from merging
    /// the given `TreeSyncDiff` with this `TreeSync` instance.
    fn verify_diff(&self, diff:TreeSyncDiff) -> Result<(), TreeSyncError> {}

    /// Merge the given diff into the `TreeSync` instance.
    fn merge_diff(&mut self, tree_sync_diff: TreeSyncDiff) -> Result<(), TreeSyncError> {}
}
```

## Open Questions/TODOs:

- [ ] Interface between TreeSync and TreeKEM
  - [ ] Include a function that allows updating the ParentHashExtension of a leaf in a
        TreeKEM instance.
- [ ] What's the `BinaryTree` API? (FK)
- [ ] How do diffs work with the key store? (FK)
  - [ ] Write an example of what kind of secrets we want to store and when, as
        well as what kind of secrets we want to delete and when.
  - [ ] Store secrets based on group + epoch.
  - [ ] Implement CRUD interface.
- [ ] Are "diff steps" interesting to keep? If unclear, I'd just keep them. (FK)
- [ ] What's the most efficient data structure for `PublicTreeKemDiff` and `TreeSyncDiff`? (FK)
  - [ ] If it's a vector, the elements should get a struct.
- [ ] Is this API sufficient for the tree kem test vectors? (FK)
  - No.
- [ ] The identifier in `TreeKem::remove` should be something else. (FK)
- [ ] Use the `Identity` struct in `PublicTreeKem` and put the leaf index in there as long as we really need it. (FK)
- [ ] Does any of these structs need internal mutability? (FK)
- [ ] Should there be shared functionality for diffs? (FK)
- [ ] `TreeSync` should have a cache for hashes. (FK)
- [ ] Design API for TreeDEM
- [ ] Rework Diff types to be abstract and independent of the binary tree implementation
- [ ] Do we want persistence for diffs?
- [ ] write second version, where TreeKEM is the shallow structure that is responsible for encryption/decryption

## Alternative Approach

With TreeSync being the deep layer and TreeKEM being shallow.

## TreeSync

An alternative to having distinct SyncLeafNode and SyncParentNode structs would
be requiring a `Node` type that implements the `TreeSyncNode` trait, which in turn
provides getter functions for the respective fields. `TreeSync` would then
expect some values to be present only if it's a leaf node (e.g. the signature
and signature key). With the `Node` being completely abstract to `TreeSync`,
it's not clear yet how much of the parent hash algorithm we can do on the
`TreeSync` layer.

Another question: Where should the caching be happening? Probably within the
TreeSyncNode, as, ideall, TreeSync should not be bothered with performance
optimizations. Depending

```rust
trait TreeSyncNode {
    /// Given a node and its index, derive a parent node.
    fn next_node(&self, index: NodeIndex) -> TreeSyncNode {}

    /// Return the value of the node relevant for the parent hash.
    /// In case of MLS, this would be the HPKEPublicKey. TreeSync
    /// can then gather everything necessary to build the
    /// `ParentHashInput` struct for a given node.
    fn parent_hash_content(&self) -> &[u8] {}

    /// Set the parent hash value of this node.
    fn set_parent_hash(&mut self, Vec<u8>) {}

    /// Get the parent hash value of this node.
    fn parent_hash(&mut self) -> &[u8] {}

    /// Return the content used to compute the tree hash of the
    /// given node. It should be lazily computed and maybe cached.
    fn tree_hash_content(&self, index: NodeIndex) -> &[u8] {}

    /// Return a reference to the encoded form of this node
    /// (without the signature).
    fn encoded_without_signature(&self) -> &[u8] {}

    /// Return the signature on the Node. This is only going to
    /// be `Some` for leaf nodes.
    fn signature(&self) -> Option<&[u8]> {}

    /// Return the signature key of the Node. This is only going to
    /// be `Some` for leaf nodes.
    fn signature_key(&self) -> Option<&SignaturePublicKey> {}
}
```


```rust
struct SyncLeafNode<Node> {
    node: Node,
}

struct SyncParentNode<Node> {
    node: Node,
    parent_hash: Vec<u8>,
    /// Tree hash of the node (not the whole tree).
    tree_hash: Vec<u8>,
}

enum SyncNode<Node> {
    LeafNode(SyncLeafNode<Node>),
    ParentNode(SyncParentNode<Node>),
}

struct TreeSync<Node> {
    BinaryTree<Option<SyncNode<Node>>>
}
```

### TreeSyncDiffs

```rust
struct TreeSyncDiff {
    nodes: Vec<(NodeIndex,Option<SyncNode>)>,
}
```

### TreeSync API

```rust
impl TreeSync<Node> {
    /// Compute the tree hash.
    fn tree_hash(&self) -> Vec<u8> {}

    /// Verify the parent hash of every parent node.
    fn verify_parent_hashes -> Result<(), TreeSyncError> {}

    /// Verify the parent hashes of the tree that would result from merging
    /// the given `TreeSyncDiff` with this `TreeSync` instance.
    fn verify_diff(&self, diff:TreeSyncDiff) -> Result<(), TreeSyncError> {}

    /// Merge the given diff into the `TreeSync` instance.
    fn merge_diff(&mut self, tree_sync_diff: TreeSyncDiff) -> Result<(), TreeSyncError> {}

    /// Create an `UpdatePath`. If no `SyncLeafNode` is given, generate a
    /// fresh one based on the existing one.
    fn create_update(&self, SyncLeafNode<Node>) -> Result<UpdatePath, TreeKemError> {}

    /// Process an Update to the tree. A `KeyPackageBundle` needs to be included
    /// if the own leaf is updated.
    fn process_update(&self, UpdatePath, impl Into<Option<KeyPackageBundle>>) -> Result<TreeKemDiff, TreeKemError> {}

    /// Adds a `KeyPackge` to the tree either by filling a blank leaf or by
    /// creating a new leaf.
    fn add(&self, KeyPackage) -> Result<TreeKemDiff, TreeKemError> {}

    /// Remove a group member by blanking the target leaf and its direct path.
    fn remove(&self, LeafIndex) -> Result<TreeKemDiff, TreeKemError> {}

    /// Merge the changes contained in a `TreeKemDiff` into the `TreeKem`.
    fn merge_diff(&mut self, diff: TreeKemDiff) -> Result<(), TreeKemError> {}


}
```

## TreeKEM Trait

```rust
trait TreeKem {
}
```
