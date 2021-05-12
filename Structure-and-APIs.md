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

TreeSync is a tree structure that keeps data in a left-balanced binary tree
structure. Not every node has to contain data. A node not containing data is
considered blank. TreeSync allows several operations to modify that data:
* update_leaf: replace the data in a leaf node with the given data and blank the
  direct path of the leaf
* remove: turn a leaf node and its direct path blank, truncate the tree
* add: add data to the first non-blank leaf or, if there are no blank leaves,
  expand the tree to the right by adding a blank intermediate node, as well as a
  new leaf containing the data. For every node in the new leaf's direct path,
  add the index of the leaf to list of unmerged nodes.
* update_path: update data in a leaf node and create a direct path by using a
  "node_seed" to create the leaf's parent node, as well as a new node seed and
  so on...

TODO: Where should we keep the `unmerged_leaves` data? On top of or underneath
the layer of abstraction?

### TreeSync Usage Examples

Order of operations:

* take a list of proposals and convert them to a list of TreeSync operations,
  i.e. a TreeSync Diff
* figure out if we need to include a path.
  * if it's our own path, prepare it ahead of time (creating private values in
    the process) and then apply the public values to TreeSync, obtaining a diff.
    * when processing a path, TreeSync will automatically compute the parent
      hash of the new leaf
    * if the value returned by parent_hash() of the current leaf is empty, it
      sets the parent hash
    * if not, it compares the result to the computed parent hash and returns an
      error if it doesn't match
* We can now use the diffs from the proposals and the path to obtain a tree hash

Generally, it might make sense to have TreeSync only deal with public values, as
that's what we want to sync in the end. Private values should be artifacts of
the preparation of changes we want to make to TreeSync.

Question: Should TreeSync be blank-aware?
* Advantages:
  * fewer things we have to hide under the node abstraction
  * less complexity in some of the TreeSync algorithms
* Disadvantage:
  * TreeSync is generally a little less generic

```rust
/// This function demonstrates how TreeSync could be used to manage a tree and could be
/// used in both create_commit and apply_commit to create a provisional tree and the
/// corresponding values (tree_hash, commit_secret, etc).
fn apply_proposals(&self, other_inputs: OtherInputs) {
    // ...
    // as Proposals are not generic, we have to translate them
    // individually to TreeSync operations
    let my_new_key_package = None;
    let mut diffs = Vec::new();
    for proposal in &proposal_list {
        let diff = match proposal {
          Update(key_package) => {
              // We process self updates later using the update_path function
              if key_package.identity() != &self.identity {
                  self.tree_sync.update(key_package.into())
              } else {
                  my_new_key_package = Some(key_package)
              }
          },
          Add(key_package) => self.tree_sync.add(key_package.into()),
          // It's not clear yet how to expose "identity" to TreeSync.
          Remove(identity) => self.tree_sync.remove(identity),
        };
        diffs.push(diff);
    }

    // Collaps the diffs so we can compute the proper parent_hash
    let diff = TreeSync::collapse_diffs(diffs);

    // How to deal with path processing?
    // * the parent hash has to be computed based on either a full
    //   TreeSync or a (collapsed) diff
    // * the result is (again) a diff
    // * maybe merge the types of Diff and TreeSync?

    // if we want to process a path and/or one of the updates was a
    // self-update.
    let diff =
        if path_required || my_key_package.is_some() {
            // The private values generated in the process are put into the key store
            // This will compute the path secret and set it in the new leaf node.
            self.tree_sync.apply_path(&key_store, diff, identity, TreeSyncLeafNode(my_key_package.unwrap()), node_seed)?
        } else {
            diff
        };

    let tree_hash = diff.tree_hash();

    // We can then prepare or apply a commit message using the proposals
    // and have TreeKEM create an UpdatePath based on the TreeSync state
    // and the private values in the KeyStore ...
}
```

Question: Where should the caching be happening? Probably within the
TreeSyncNode, as, ideally, TreeSync should not be bothered with performance
optimizations.

Question: Do we want TreeSync to be blank-aware, or is that a detail
that should be covered by the Node implementation? Making TreeSync non-blank
aware would probably complicate the representation of some of the algorithms.

There are a few values that either TreeSync itself can store, or we need getters
and setters that give TreeSync access.

It's not clear if it's better to have distinct traits for parent and leaf nodes.
Some functions are only relevant for leaf nodes (e.g. signature, etc), which
would then return None or an error on a non-leaf node. On the other hand, it
would keep things simple as we only require one trait.

```rust
trait TreeSyncNode {
    type NodeSeed;
    /// Return the value of the node relevant for the parent hash.
    /// In case of MLS, this would be the HPKEPublicKey. TreeSync
    /// can then gather everything necessary to build the
    /// `ParentHashInput` struct for a given node.
    /// Generally, we have to abstract away the parent hash, because
    /// it needs to go into the key package.
    fn parent_hash_content(&self) -> &[u8] {}

    /// Set the parent hash value of this node.
    fn set_parent_hash(&mut self, Vec<u8>) {}

    /// Get the parent hash value of this node.
    fn parent_hash(&mut self) -> &[u8] {}

    /// Return the content used to compute the tree hash of the
    /// given node. It should be lazily computed and may be cached.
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

    /// Create a TreeSyncNode and a new node_seed from a node_seed.
    fn from_node_seed(node_seed: NodeSeed) -> (Self, NodeSeed) {}
}
```

In the following, Node would have to implement `TreeSyncNode`.

```rust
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

* update: replace the data in a leaf node with the given data and blank the
  direct path of the leaf
* remove: turn a leaf node and its direct path blank, truncate the tree
* add: add data to the first non-blank leaf or, if there are no blank leaves,
  expand the tree to the right by adding a blank intermediate node, as well as a
  new leaf containing the data. For every node in the new leaf's direct path,
  add the index of the leaf to list of unmerged nodes.
* update_path: update data in a leaf node and create a direct path by using a
  "node_seed" to create the leaf's parent node, as well as a new node seed and
  so on...

```rust
impl TreeSync<Node> {
    /// Compute the tree hash.
    fn tree_hash(&self) -> Vec<u8> {}

    /// Verify the parent hash of every parent node.
    fn verify_parent_hashes -> Result<(), TreeSyncError> {}

    /// Merge the given diff into the `TreeSync` instance.
    fn merge_diff(&mut self, tree_sync_diff: TreeSyncDiff) -> Result<(), TreeSyncError> {}

    /// Update a leaf node. We might have to pass in a LeafIndex as well.
    fn update_leaf(&self, TreeSyncNode) -> TreeSyncDiff {}

    /// Adds a `KeyPackge` to the tree either by filling a blank leaf or by
    /// creating a new leaf. Blanks the new leaf's direct path.
    fn add(&self, KeyPackage) -> Result<TreeSyncDiff, TreeKemError> {}

    /// Remove a group member by blanking the target leaf and its direct path.
    fn remove(&self, LeafIndex) -> Result<TreeSyncDiff, TreeKemError> {}

    /// Update a leaf node, as well as its direct path based on a node_seed
    fn update_path(&self, TreeSyncNode) -> TreeSyncDiff {}

    /// Merge the changes contained in a `TreeKemDiff` into the `TreeKem`.
    fn merge_diff(&mut self, diff: TreeKemDiff) -> Result<(), TreeKemError> {}
}
```

## TreeKEM Trait

TreeKEM would take the "node seed" discussed above and encrypt/decrypt it. For
encryption/decryption it would need access to a TreeSync instantiation, where
`Node` is a `TreeKemNode`, which in turn provides the functions that TreeKEM
needs. In particular, it would have to provide access to the public keys of each
node.

```rust
trait TreeKem {
}
    ```
