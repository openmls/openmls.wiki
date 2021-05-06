# Ideas for an API structure of OpenMLS

![API Structure](./static/openmls-apis.svg)

## TreeKEM

If the KeyStore has the capability to store leaf KeyPackageBundles and node
private keys, we can get rid of the `PrivateTreeKem` instead pass in a
`KeyStore` reference and use the public values to look up the private values in
the `KeyStore`.

```
struct TreeKem {
    public: PublicTreeKem,
    private: PrivateTreeKem,
}
```


```
stuct PublicTreeKem {
    own_leaf: LeafIndex, // To identify the own node. Could be replaced by an Identity.
    nodes: BinaryTree<Option<Node>>, // The tree. Blank nodes are represented by None.
}
```

```
struct PrivateTreeKem {
    key_package_bundle: KeyPackageBundle,
    path_keys: Vec<HpkePrivateKey>,
}
```

### Diffs

All functions that would result in a change to the tree return a diff instead.
Diffs exist for the private and the public parts of the tree.

```
struct PublicTreeKemDiff {
    /// When merging, the node with the first tuple entry is overridden with the second tuple entry.
    nodes: Vec<(NodeIndex,Option<Node>)>,
}
```

```
struct PrivateTreeKemDiff {
    option_kp_bundle: Option<KeyPackageBundle>, // Only present if own leaf was updated.
    option_commit_secret: Option<CommitSecret>, // Not sure if this should be Option or potentially just an empty string. Only present if path was included.
    path_keys: Vec<HpkePrivateKey>, // This should be used to override values of the existing path_keys entry-by-entry.
}
```


```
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

```
impl TreeKemDiff {
    /// Merge this TreeKemDiff with the input TreeKemDiff. If the diffs disagree,
    /// the input diff has priority.
    fn merge(&mut self, TreeKemDiff) -> Result<(), TreeKemDiffError>
}

```

### TreeKEM API
```
impl TreeKem {
    /// Create an UpdatePath. If no KeyPackageBundle is given, generate a fresh
    /// one based on the existing one.
    fn create_update(&self, Option<KeyPackageBundle>) -> Result<UpdatePath, TreeKemError>

    /// Process an Update to the tree. A KeyPackageBundle needs to be included
    /// if the own leaf is updated.
    fn process_update(&self, UpdatePath, Option<KeyPackageBundle>) -> Result<TreeKemDiff, TreeKemError>

    /// Adds a KeyPackge to the tree either by filling a blank leaf or by
    /// creating a new leaf.
    fn add(&self, KeyPackage) -> Result<TreeKemDiff, TreeKemError>

    /// Remove a group member by blanking the target leaf and its direct path.
    fn remove(&self, LeafIndex) -> Result<TreeKemDiff, TreeKemError>

    /// Merge the changes contained in a `TreeKemDiff` into the `TreeKem`.
    fn merge_diff(&mut self, diff: TreeKemDiff) -> Result<(), TreeKemError>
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

```
struct SyncLeafNode {
    encoded_kp: Vec<u8>,
    parent_hash: Vec<u8>,
    tree_hash: Vec<u8>,
}

struct SyncParentNode {
    parent_hash: Vec<u8>,
    tree_hash: Vec<u8>,
}

enum SyncNode {
    LeafNode(SyncLeafNode),
    ParentNode(SyncParentNode),
}
```

### TreeSyncDiffs

A `TreeSyncDiff` can be computed from a `PublicTreeKemDiff`.

```
struct TreeSyncDiff {
    nodes: Vec<(NodeIndex,Option<SyncNode>)>,
}
```


### TreeSync API
```
struct TreeSync {
    /// The tree. Blank nodes are represented by None.
    nodes: BinaryTree<Option<SyncNode>>,
}

impl TreeSync {
    /// Build a new `TreeSync` instance from a `PublicTreeKem` instance.
    fn from_public_tree_kem(&public_tree_kem: PublicTreeKem) -> Self

    /// Compute the tree hash.
    fn tree_hash(&self) -> Vec<u8>

    /// Verify the parent hash of every parent node.
    fn verify_parent_hashes -> Result<(), TreeSyncError>

    /// Verify the parent hashes of the tree that would result from merging
    /// the given `TreeSyncDiff` with this `TreeSync` instance.
    fn verify_diff(&self, diff:TreeSyncDiff) -> Result<(), TreeSyncError>

    /// Merge the given diff into the `TreeSync` instance.
    fn merge_diff(&mut self, tree_sync_diff: TreeSyncDiff) -> Result<(), TreeSyncError>
}

```

## Open Questions/TODOs:

* Interface between TreeSync and TreeKEM
  * Include a function that allows updating the ParentHashExtension of a leaf in a
    TreeKEM instance.
