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

```
impl TreeKemDiff {
    /// Merge this TreeKemDiff with the input TreeKemDiff. If the diffs disagree, the input diff has priority.
    fn merge(&mut self, TreeKemDiff) -> Result<(), TreeKemDiffError>
}

```


```
impl TreeKem {
    /// Create an UpdatePath. If no KeyPackageBundle is given, generate a fresh one based on the existing one.
    fn create_update(&self, Option<KeyPackageBundle>) -> Result<UpdatePath, TreeKemError>

    /// Process an Update to the tree. A KeyPackageBundle needs to be included if the own leaf is updated.
    fn process_update(&self, UpdatePath, Option<KeyPackageBundle>) -> Result<TreeKemDiff, TreeKemError>

    /// Adds a KeyPackge to the tree either by filling a blank leaf or by creating a new leaf.
    fn add(&self, KeyPackage) -> Result<TreeKemDiff, TreeKemError>

    /// Remove a group member by blanking the target leaf and its direct path.
    fn remove(&self, LeafIndex) -> Result<TreeKemDiff, TreeKemError>

    /// Merge the changes contained in a `TreeKemDiff` into the `TreeKem`.
    fn merge_diff(&mut self, diff: TreeKemDiff) -> Result<(), TreeKemError>
}
```
