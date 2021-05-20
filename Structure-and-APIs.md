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
considered blank.

TreeSync relies on the `TreeSyncNode` to represent the layer of abstraction
below it.

```rust
trait TreeSyncNode {
    /// NodeSeed represent a value from which a (parent) `TreeSyncNode` can be
    /// generated. In MLS, this corresponds to a path_secret.
    type NodeSeed;

    /// Return the value of the node relevant for the parent hash.
    /// In case of MLS, this would be the HPKEPublicKey. TreeSync
    /// can then gather everything necessary to build the
    /// `ParentHashInput` struct for a given node.
    /// Generally, we have to abstract away the parent hash, because
    /// it needs to go into the key package.
    fn parent_hash_content(&self) -> &[u8] {}

    /// Get the list of unmerged leaves.
    fn unmerged_leaves(&self) -> &[LeafIndex] {}

    /// Clear the list of unmerged leaves.
    fn clear_unmerged_leaves(&mut self) {}

    /// Add a `LeafIndex` to the node's list of unmerged leaves.
    fn add_unmerged_leaf(&mut self, LeafIndex) {}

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

Questions:

- should there be two different TreeSyncNode types (or an enum)? One for parent, one for
  leaf? If not, some functions like `signature()` have to return an option type,
  as they don't apply to parent nodes.
- should the caching of values take place at or underneath the TreeSync
  abstraction layer?
- [x] What's a `NodeSeed`? (FK)
  - I added a comment on the type (kk)

### TreeSync API

- update: replace the data in a leaf node with the given data and blank the
  direct path of the leaf
- remove: turn a leaf node and its direct path blank, truncate the tree
- add: add data to the first non-blank leaf or, if there are no blank leaves,
  expand the tree to the right by adding a blank intermediate node, as well as a
  new leaf containing the data. For every node in the new leaf's direct path,
  add the index of the leaf to list of unmerged nodes.
- update_path: update data in a leaf node and create a direct path by using a
  "node_seed" to create the leaf's parent node, as well as a new node seed and
  so on...

```rust
struct TreeSync<Node: TreeSyncNode> {
    BinaryTree<Option<Node>>
}

impl TreeSync<Node: TreeSyncNode> {
    /// Compute the tree hash.
    fn tree_hash(&self) -> Vec<u8> {}

    /// Verify the parent hash of every parent node in the tree.
    fn verify_parent_hashes -> Result<(), TreeSyncError> {}

    /// Merge the given diff into the `TreeSync` instance.
    fn merge_diff(&mut self, tree_sync_diff: TreeSyncDiff) -> Result<(), TreeSyncError> {}

    /// Update a leaf node. We might have to pass in a LeafIndex as well.
    fn update_leaf(&self, leaf_node: TreeSyncNode) -> TreeSyncDiff {}

    /// Adds a new leaf to the tree either by filling a blank leaf or by
    /// creating a new leaf. Blanks the new leaf's direct path.
    fn add(&self, leaf_node: TreeSyncNode) -> Result<TreeSyncDiff, TreeSyncError> {}

    /// Remove a group member by blanking the target leaf and its direct path.
    fn remove(&self, leaf_index: LeafIndex) -> Result<TreeSyncDiff, TreeSyncError> {}

    /// Create an empty diff based on this TreeSync instance. This exists so that an
    /// `update_path` can be computed even when there are no other changes.
    fn empty_diff(&self) -> TreeSyncDiff {}

    /// Process a given update path, consisting of a vector of `TreeSyncNode`. This
    /// function
    /// * replaces the nodes in the direct path of the given `leaf_node` with the
    ///   the ones in `path`,
    /// * determines the lowest common ancestor of the given `leaf_node` and our own
    ///   leaf and creates a new path based on the given `node_seed` from that
    ///   ancestor and
    /// * checks that the node contents resulting from the two steps are consistent.
    fn process_update_path(&self, key_store: &KeyStore, leaf_node: TreeSyncNode, node_seed: NodeSeed, path: Vec<TreeSyncNode>) -> TreeSyncDiff {}
}
```

Note, that the `update_path` function has to be defined on top of a diff. This
is because the computation and setting of new parent hashes in the new path has
to be done as the last step of a number of changes and has to take all earlier
changes into account.

All other changes are pretty much independent operations (if the list of commits
is "valid" according to the spec).

Questions:

- [x] Why does the `SyncNode` get parametrized with a `TreeSyncNode`? Also, it's not parametrized at all further down. (FK)
  - good catch, that was a relic from an earlier revision (kk)
- [x] You can't have two `merge_diff` functions 😄 Why should the `TreeSync` merge a `TreeKemDiff`? (FK)
  - I removed one of those. There were a few copy-paste errors where it was
    still `TreeKem` instead of `TreeSync` (kk)
- [ ] I don't think I understand what's happening in the node and what's happening in the tree. (FK)
  - Then I probably need to either implement some of the functions or have a
    better usage example for `TreeSync` (kk)

### TreeSyncDiffs

```rust
struct TreeSyncDiff {
    nodes: Vec<(NodeIndex,Option<SyncNode>)>,
}

impl TreeSyncDiff {
    /// Merge this diff with another diff. This is so that a collected diff can be
    /// created off of which an `update_path` operation can be performed.
    fn apply_diff(&mut self, diff: TreeSyncDiff) {}

    /// Update a leaf node with the given `leaf_node`, as well as its direct path based on the `node_seed`.
    /// This also computes and sets the `parent_hash` of all nodes involved. This funtion returns the diff
    /// resulting from the changes to the TreeSync instance, as well as a list of `NodeSeed`s derived
    /// from the initial `NodeSeed`.
    fn create_update_path(&self, key_store: &KeyStore, leaf_node: TreeSyncNode, node_seed: NodeSeed) -> (TreeSyncDiff, Vec<NodeSeed>) {}

    /// Compute the tree hash of the TreeSync instance we would get when merging the diff.
    fn tree_hash(&self) -> Vec<u8> {}
}
```

Question:

- The TreeSyncDiff is not very well thought out. It feels like it might be
  possible to merge TreeSync and TreeSyncDiff such that every TreeSync is
  potentially a diff. This would mean that every TreeSync instance has an
  optional reference to another TreeSyncDiff, for which it would be a diff. I'm
  not sure, though, if this causes problems in other places such as performance
  or code complexity.
- It's not clear, what the interaction with the KeyStore would look like in
  terms of abstraction. Maybe `NodeSeed` would have to offer a few functions
  that return values that are compatible with the KeyStore API.

### TreeSync Usage Example

```rust
/// This function demonstrates how TreeSync could be used to manage a tree and could be
/// used in both create_commit and apply_commit to create a provisional tree and the
/// corresponding values (tree_hash, commit_secret, etc).
/// It returns the diff resulting from the operations applied to the TreeSync instance,
/// as well as the vector of `NodeSeed`s that can then be encrypted using TreeKEM.
fn apply_proposals(&self, other_inputs: OtherInputs) -> Result<(TreeSyncDiff,Vec<NodeSeed>), ApplyProposalsError>{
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
                  self.tree_sync.update_leaf(key_package.into())
              } else {
                  my_new_key_package = Some(key_package)
              }
          },
          Add(node) => self.tree_sync.add(key_package.into()),
          // It's not clear yet how to expose "identity" to TreeSync.
          Remove(identity) => self.tree_sync.remove(identity),
        };
        diffs.push(diff);
    }

    // Collaps the diffs so we can compute the proper parent_hash
    let collaped_diff = diffs.iter().fold(self.empty_diff(), |folded_diff, current_diff| folded_diff.apply_diff(current_diff));

    // If we want to process a path and/or one of the updates was a
    // self-update.
    if path_required || my_key_package.is_some() {
        // The private values generated in the process are put into the key store
        // This will compute the path secret and set it in the new leaf node.
        collapsed_diff.update_path(&key_store, diff, identity, TreeSyncLeafNode(my_key_package.unwrap()), node_seed)?;
    } else {
        (collapsed_diff, vec![])
    }
}
```

Questions:

- [x] `self.tree_sync.update(key_package.into())` is called but this function doesn't exist. (FK)
  - fixed. It should have been `update_leaf` (kk)
- [ ] All `TreeSync` functions return a diff such that subsequent calls will not
      know about the previous changes. I didn't think it through, but don't we
      run into trouble with this? (FK) Would it be easier to operate on a
      mutable diff object instead? This would also avoid having to fold the
      diffs.
  - Good question. I believe pretty much all changes are independent, except for
    the `update_path`, which needs to be the last operation, since it has to
    compute and set the `parent_hash` for all nodes in the path (kk)
  - The question how the diff works is somewhat orthogonal. We could have a
    mutable diff, or we could have independent ones and merge in the end. No
    strong opinion there (kk)

## TreeKEM Trait

TreeKEM would take one of the "node seed" discussed above and encrypt/decrypt
it. For encryption/decryption it would need access to a TreeSync instance, where
`Node` implements `TreeKemNode`, which in turn provides the functions that
TreeKEM needs. In particular, it would have to provide access to the public keys
of each node.

```rust
trait TreeKemNode {
    /// Encrypt a given plaintext to the node's public key.
    fn encrypt(&self, plaintext: &[u8]) -> HpkeCiphertext

    /// Decrypt a given ciphertext using the secret key corresponding to the node.
    fn decrypt(&self, key_store: &KeyStore, ciphertext: &HpkeCiphertext) -> Vec<u8>
}

trait TreeKem {
    /// Create an UpdatePath by encrypting a vector of `NodeSeed`s
    /// to the direct path of our own leaf.
    fn encrypt_path(&self, path: Vec<NodeSeed>) -> Result<UpdatePath, TreeKemError>

    /// Decrypt an UpdatePath, returning a `NodeSeed`, which can then be used
    /// to call `update_path` with.
    fn decrypt_path(&self, update_path: UpdatePath) -> Result<NodeSeed, TreeKemError>
}

```

Questions:
* Should we allow TreeKEM to know about KeyPackages or do we draw the
  abstraction line at public keys? It needs to know about KeyPackages to be able
  to return an UpdatePath. Otherwise it would be a vector of UpdatePathNode.

```rust
impl<T: TreeKemNode + TreeSyncNode> TreeKem for TreeSync<T> {
}
```
