## API Design Proposals for TreeSync and the Underlying Binary Tree

An original proposal can be found on [this wiki
page](https://github.com/openmls/openmls/wiki/Structure-and-APIs).

The idea remains the same that we have a tree, which is immutable safe for the
ability to merge a tree diff.

An initially empty tree diff can be created from a tree and subsequently changed
according to the Diff API.

Once all the desired changes have been performed on the diff, the diff can be
made into a "StagedDiff", which can then be merged in to the tree.

This structure is the same for the underlying binary tree and TreeSync, which
includes an instance of a binary tree.

We begin by defining the Binary Tree API and the associated Diff API.

### Binary Tree and Diff APIs

One problem is that some functionality is required both when handling a diff and
when handling a tree. The solution so far has been to implement the
functionality on the diff and create an empty diff when it is required by a tree
instance. This is the case both for TreeSync and for the BinaryTree.

#### Binary Tree API

```rust
    /// Create a tree from the given vector of nodes. The vector of nodes can't
    /// be empty and has to yield a full, left-balanced binary tree. The nodes
    /// in the tree are ordered in the array-representation. This function
    /// throws a `InvalidNumberOfNodes` error if the number of nodes does not
    /// allow the creation of a full, left-balanced binary tree and an
    /// `OutOfRange` error if the number of given nodes exceeds the range of
    /// `NodeIndex`.
    pub(crate) fn new(nodes: Vec<T>) -> Result<Self, ABinaryTreeError> {}

    /// Vector of leaves sorted from left to right in the tree.
    pub(crate) fn leaves(&self) -> Result<Vec<&T>, ABinaryTreeError> {}

    /// Merge a given diff into the tree.
    pub(crate) fn merge_diff(&mut self, diff: StagedAbDiff<T>) -> Result<(), ABinaryTreeError> {}
```

#### Binary Tree Diff API

##### NodeReference API

Both the Binary Tree and the Binary Tree Diff are oblivious to blank nodes. This
means that some algorithms have to be implemented above this layer of
abstraction. An example is the resolution computation. This means that this API
needs to provide some way to navigate from individual nodes to their respective
children. To keep the API somewhat generic, we have introduced the
`NodeReference` struct. A given `NodeReference` struct can be de-referenced to
obtain an immutable reference to the node's content or it can be used to obtain
a `NodeReference` to one of the node's children.

```rust
    /// Returns a reference to the node's content.
    pub(crate) fn try_deref(&self) -> Result<&T, ABinaryTreeDiffError> {}

    /// Returns true if the NodeReference references a leaf node.
    pub(crate) fn is_leaf(&self) -> bool {}

    /// Returns a reference to the sibling of the referenced node. Returns an
    /// error when the reference points to the root node or to a node not in the
    /// tree.
    pub(crate) fn sibling(self) -> Result<NodeReference<'a, T>, ABinaryTreeDiffError> {}

    /// Returns a reference to the left child of the referenced node. Returns an
    /// error when the reference points to a leaf node or to a node not in the
    /// tree.
    pub(crate) fn left_child(self) -> Result<NodeReference<'a, T>, ABinaryTreeDiffError> {}

    /// Returns a reference to the right child of the referenced node. Returns an
    /// error when the reference points to a leaf node or to a node not in the
    /// tree.
    pub(crate) fn right_child(self) -> Result<NodeReference<'a, T>, ABinaryTreeDiffError> {}

    /// If the NodeReference references a leaf node, return that leaf's leaf index.
    pub(crate) fn leaf_index(&self) -> Option<LeafIndex> {}
```

##### Diff API

```rust
    /// Replace the content of the node at the given leaf index with new
    /// content.
    pub(crate) fn replace_leaf(
        &mut self,
        leaf_index: LeafIndex,
        new_leaf: T,
    ) -> Result<(), ABinaryTreeDiffError> {}

    /// Extend the tree by a leaf and its new parent node.
    pub(crate) fn add_leaf(
        &mut self,
        parent_node: T,
        new_leaf: T,
    ) -> Result<LeafIndex, ABinaryTreeDiffError> {}

    /// Obtain a `NodeReference` to the leaf with the given `LeafIndex`.
    pub(crate) fn leaf(
        &'a self,
        leaf_index: LeafIndex,
    ) -> Result<NodeReference<'a, T>, ABinaryTreeDiffError> {}

    /// Returns references to the leaves of the tree in order from left to
    /// right. NOTE: This is used to find blank leaves to place new members
    /// into.
    pub(crate) fn leaves(&'a self) -> Result<Vec<NodeReference<'a, T>>, ABinaryTreeDiffError> {}

    /// Sets all nodes in the direct path to a copy of the given node. NOTE:
    /// This is used to blank a direct path.
    pub(crate) fn set_direct_path_nodes(
        &mut self,
        leaf_index: LeafIndex,
        node: &T,
    ) -> Result<(), ABinaryTreeDiffError> {}

    /// Sets the nodes in the direct path of the given leaf index to the nodes
    /// given in the `path`. Returns an error if the `leaf_index` is not in the
    /// tree or if the given `path` is longer or shorter than the direct path.
    /// NOTE: This function is used to replace a direct path with new nodes
    /// (e.g. when performing an own update).
    pub(crate) fn set_direct_path(
        &mut self,
        leaf_index: LeafIndex,
        path: Vec<T>,
    ) -> Result<(), ABinaryTreeDiffError> {}

    /// Given two leaf indices, returns the position of the shared subtree root
    /// in the direct path of the first leaf index. NOTE: This function is
    /// required in the process of finding the right ciphertext to decrypt in a
    /// received `UpdatePathNode`.
    pub(crate) fn subtree_root_position(
        &self,
        leaf_index_1: LeafIndex,
        leaf_index_2: LeafIndex,
    ) -> Result<usize, ABinaryTreeDiffError> {}

    /// Returns the copath node of the `leaf_index_1` that is in the direct path
    /// of `leaf_index_2`. Returns an error if both leaf indices are the same.
    /// NOTE: This function is required in the process of finding the private
    /// key to decrypt a received `UpdatePathNode`.
    pub(crate) fn subtree_root_copath_node(
        &'a self,
        leaf_index_1: LeafIndex,
        leaf_index_2: LeafIndex,
    ) -> Result<NodeReference<'a, T>, ABinaryTreeDiffError> {}

    /// This function applies the given function to every node in the tree,
    /// starting with the leaves. In addition to the node itself, the function
    /// takes as input the results of the function applied to its children.
    /// NOTE: This function is required to compute the treehash and set the
    /// treehash caches in each node.
    pub(crate) fn fold_tree<F, E>(
        &mut self,
        f: F,
    ) -> Result<Result<Vec<u8>, E>, ABinaryTreeDiffError>
    where
        F: Fn(
                &mut T,
                Option<LeafIndex>,
                Result<Vec<u8>, E>,
                Result<Vec<u8>, E>,
            ) -> Result<Vec<u8>, E>
            + Copy,
    {}

    /// This applies the given function to the lowest common ancestor (i.e. the
    /// subtree root), as well as the direct path from that node to the root.
    /// NOTE: This function is used to set the private keys when receiving a
    /// Welcome message or when receiving an UpdatePath. We don't want to fully
    /// replace the nodes here, because they might have unmerged leaves that
    /// we'd need to explicitly copy to the new nodes.
    pub(crate) fn apply_to_subtree_path<F, E>(
        &mut self,
        leaf_index_1: LeafIndex,
        leaf_index_2: LeafIndex,
        mut f: F,
    ) -> Result<(), ABinaryTreeDiffError>
    where
        F: FnMut(&mut T) -> Result<(), E>,
    {}

    /// Apply the given function `f` to all nodes in the direct path of the
    /// given `LeafIndex`. NOTE: This function is used to add the leaf index of
    /// a newly added leaf to the `unmerged_leaves` of all nodes in its direct
    /// path.
    pub(crate) fn apply_to_direct_path<F, E>(
        &mut self,
        leaf_index: LeafIndex,
        f: F,
    ) -> Result<(), ABinaryTreeDiffError>
    where
        F: Fn(&mut T) -> Result<(), E>,
    {}

    /// Returns a vector of `NodeReference` instances, each one referencing a
    /// node in the direct path of the given `LeafIndex`, ordered from the
    /// parent of the corresponding leaf to the root of the tree.
    pub(crate) fn direct_path(
        &'a self,
        leaf_index: LeafIndex,
    ) -> Result<Vec<NodeReference<'a, T>>, ABinaryTreeDiffError> {}

    pub(crate) fn root(&'a self) -> Result<NodeReference<'a, T>, ABinaryTreeDiffError> {}

    /// Returns an unordered vector with references to all nodes. NOTE: This is
    /// required for parent hash verification when receiving a new tree.
    pub(crate) fn all_nodes(&'a self) -> Vec<NodeReference<'a, T>> {}

    /// FIXME: This is a temporary solution to return a reference to a node's
    /// content without relying on the NodeReference as its own object.
    pub(crate) fn dereference(
        &'a self,
        node_ref: NodeReference<'a, T>,
    ) -> Result<&'a T, ABinaryTreeDiffError> {}

```

### TreeSync and Diff APIs

#### TreeSync API

```rust
    /// Return the tree hash of the root node.
    pub(crate) fn tree_hash(&self) -> &[u8] {}

    /// Merge the given diff into the `TreeSync` instance, refreshing the
    /// `tree_has` value in the process.
    pub(crate) fn merge_diff(
        &mut self,
        tree_sync_diff: StagedTreeSyncDiff,
    ) -> Result<(), TreeSyncError> {}

    /// Create an empty diff based on this TreeSync instance all operations
    /// are created based on an initial, empty diff.
    pub(crate) fn empty_diff(&self) -> TreeSyncDiff {}

    /// For use with a Welcome message.
    pub(crate) fn from_nodes_with_secrets(
        backend: &impl OpenMlsCryptoProvider,
        ciphersuite: &Ciphersuite,
        node_options: &[Option<Node>],
        sender_index: LeafIndex,
        path_secret_option: Option<PathSecret>,
        key_package_bundle: KeyPackageBundle,
    ) -> Result<Self, TreeSyncError> {}

    /// Create a TreeSync instance from a vector of nodes. TODO: Document what
    /// validation checks we are doing here.
    pub(crate) fn from_nodes(
        backend: &impl OpenMlsCryptoProvider,
        ciphersuite: &Ciphersuite,
        node_options: &[Option<Node>],
        key_package_bundle: KeyPackageBundle,
    ) -> Result<Self, TreeSyncError> {}

    /// Return a list of tuples of `(LeafIndex, &KeyPackage)` according to the
    /// non-blank leaves of the tree.
    pub(crate) fn leaves(&self) -> Result<Vec<(LeafIndex, &KeyPackage)>, TreeSyncError> {}
    ```

#### TreeSync Diff API

```rust
    /// Update an existing leaf node and blank the nodes in the updated leaf's
    /// direct path. Returns an error if the target leaf is blank.
    pub(crate) fn update_leaf(
        &mut self,
        leaf_node: KeyPackage,
        leaf_index: LeafIndex,
    ) -> Result<(), TreeSyncDiffError> {}

    /// Adds a new leaf to the tree either by filling a blank leaf or by
    /// creating a new leaf, inserting intermediate blanks as necessary. This
    /// also adds the leaf_index of the new leaf to the `unmerged_leaves` state
    /// of the parent nodes in its direct path.
    pub(crate) fn add_leaf(&mut self, leaf_node: KeyPackage) -> Result<(), TreeSyncDiffError> {}

    /// Remove a group member by blanking the target leaf and its direct path.
    pub(crate) fn blank_leaf(&mut self, leaf_index: LeafIndex) -> Result<(), TreeSyncDiffError> {}

    /// This function is used to apply our own `path` to this `TreeSync` instance.
    pub(crate) fn apply_own_update_path(
        &mut self,
        backend: &impl OpenMlsCryptoProvider,
        ciphersuite: &Ciphersuite,
        key_package_bundle_payload: KeyPackageBundlePayload,
        credential_bundle: &CredentialBundle,
    ) -> Result<(KeyPackage, Vec<PlainUpdatePathNode>, CommitSecret), TreeSyncDiffError> {}

    /// This function is used to apply the received `path` to this `TreeSync` instance.
    pub(crate) fn apply_received_update_path(
        &mut self,
        backend: &impl OpenMlsCryptoProvider,
        ciphersuite: &Ciphersuite,
        sender_leaf_index: LeafIndex,
        key_package: &KeyPackage,
        path: Vec<ParentNode>,
        path_secret: PathSecret,
    ) -> Result<(), TreeSyncDiffError> {}

    /// Compute the resolution of the copath of the leaf node corresponding to
    /// the given leaf index. This includes the neighbour of the given leaf. If
    /// an exclusion list is given, do not add the public keys of the leaves
    /// given in the list.
    pub(crate) fn copath_resolutions(
        &self,
        leaf_index: LeafIndex,
        exclusion_list: &[LeafIndex],
    ) -> Result<Vec<Vec<HpkePublicKey>>, TreeSyncDiffError> {}

    /// Verify the parent hashes of all nodes in the tree. NOTE: This is needed
    /// when validating a received `RatchetTreeExtension` or similar.
    pub(crate) fn verify_parent_hashes(
        &self,
        backend: &impl OpenMlsCryptoProvider,
        ciphersuite: &Ciphersuite,
    ) -> Result<(), TreeSyncDiffError> {}

    /// This turns the diff into a staged diff. In the process, the diff
    /// computes and sets the new tree hash.
    pub(crate) fn to_staged_diff(
        mut self,
        backend: &impl OpenMlsCryptoProvider,
        ciphersuite: &Ciphersuite,
    ) -> Result<StagedTreeSyncDiff, TreeSyncDiffError> {}

    /// Returns the position of the shared subtree root in the direct path of
    /// the given leaf index. NOTE: This is required by TreeKEM to figure out
    /// the position of the target ciphertext in an `UpdatePath`.
    pub(crate) fn subtree_root_position(
        &self,
        leaf_index: LeafIndex,
    ) -> Result<usize, TreeSyncDiffError> {}

    /// Returns the positions in the filtered copath resolution (i.e. the
    /// position in the copath, as well as the position in the resolution of the
    /// copath node), as well as the matching private key. NOTE: This is
    /// required by TreeKEM to figure out the key we need to decrypt, as well as
    /// the position of the target ciphertext in an `UpdatePath`.
    pub(crate) fn decryption_key(
        &self,
        sender_leaf_index: LeafIndex,
        exclusion_list: &[LeafIndex],
    ) -> Result<(&HpkePrivateKey, usize), TreeSyncDiffError> {}
```
