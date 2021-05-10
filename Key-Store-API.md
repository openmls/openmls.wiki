## CRUD API for the Key Store

The Key Store is meant to act as an interface to a storage backend for
cryptographic key material.

The Key Store currently supports Init-KeyPackageBundles and CredentialBundles,
neither of which are tied to a group.

### Temporary Key Material and Persistence

When creating or processing a commit, a provisional group state is created,
including both tree and KeySchedule secrets. When processing a commit, the
resulting secrets can simply be re-derived by re-processing the commit message.
However, when creating a commit, the secrets are freshly sampled and must be
kept available until the client knows that the commit was successful (i.e. it
was distributed by the DS). If the secrets are lost (e.g. due to memory
corruption or a device crash) between creating the commit and the decision to
process, the client is effectively locked out of the group. Consequently, the
client needs to be able to store temporary key material in the key store with
the ability to later either confirm and keep or delete the secrets.


### Group-Specific Key Material

The KeyStore should also support group-specific key material. In particular, it
should support the storage of leaf KeyPackages, as well as public/private
keypairs in the client's path. In addition, it should be able to store symmetric
secrets from the key schedule.


```rust
enum Label {
    CommitSecret,
    EpochSecret,
    // ...
}

enum SymmetricSecret {
    CommitSecret(CommitSecret),
    EpochSecret(EpochSecret),
    // ...
}

/// Struct to store group-specific secrets.
struct EpochSecrets {
    /// Symmetric secrets
    secrets: Map<Label, SymmetricSecret>,
    path_keys: Vec<HpkePrivateKey>,
    leaf_key_package_bundle: KeyPackageBundle,
}

pub struct KeyStore {
    /// Map from a `Credential`'s signature public key to the corresponding
    /// `CredentialBundle`.
    credential_bundles: RwLock<HashMap<SignaturePublicKey, CredentialBundle>>,
    /// Map from key package hashe to the corresponding `KeyPackageBundle`
    init_key_package_bundles: RwLock<HashMap<Vec<u8>, KeyPackageBundle>>,
    /// Map from a `GroupId` and `EpochId` to a `GroupKeyStore` containing
    /// that group's specific secrets.
    epoch_secrets: RwLock<HashMap<(GroupId, EpochId), EpochSecrets>>,
}
```
