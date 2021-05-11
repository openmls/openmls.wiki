![](https://img.shields.io/badge/status-wip-orange.svg?style=for-the-badge)

The OpenMLS key store is used to store all private and public key material that is persisted.
Temporary values are held in memory by the library unless stated otherwise (see [discussion below](#temporary-key-material-and-persistence)).
We define a key store API trait and give one implementation.
Other implementations are possible if key material is supposed to be stored differently.

See the [Key store playground](https://github.com/franziskuskiefer/key-store-rs) for code examples.

## Temporary Key Material and Persistence

When creating or processing a commit, a provisional group state is created, including both tree and KeySchedule secrets.
When processing a commit, the resulting secrets can simply be re-derived by re-processing the commit message.
However, when creating a commit, the secrets are freshly sampled and must be kept available until the client knows that the commit was successful, i.e. it was distributed by the DS.
If the secrets are lost between creating the commit and the decision to
process, e.g. due to memory corruption or a device crash, the client is effectively locked out of the group.
Consequently, the client needs to be able to store temporary key material in the key store with the ability to later either confirm and keep or delete the secrets.

## Values

The following list gives a comprehensive overview of supported secret types.

- asymmetric secrets
  - credential bundle
  - key package bundle
  - private tree
    - HPKE key pair
    - path keys
- symmetric secrets
  - epoch secrets
    - init secret
    - sender data secret
    - encryption secret
    - exporter secret
    - authentication secret
    - external secret
    - confirmation key
    - membership key
    - resumption secret
  - secret tree
    - handshake ratchet
    - application ratchet
  - private tree
    - path secrets
    - commit secret

### Group-Specific Key Material

In addition to the long-term key material the KeyStore supports group-specific key material.
In particular, leaf key packages, as well as keypairs in the client's path are stored in the key store.
In addition, it symmetric secrets from the key schedule are stored.

```rust
/// Struct to store group-specific secrets.
struct EpochSecrets {
    // Symmetric secrets
    init_secret: InitSecret,
    sender_data_secret: SenderDataSecret,
    encryption_secret: EncryptionSecret,
    exporter_secret: ExporterSecret,
    authentication_secret: AuthenticationSecret,
    external_secret: ExternalSecret,
    confirmation_secret: ConfirmationKey,
    membership_key: MembershipKey,
    resumption_secret: ResumptionSecret,
    handshake_ratchet_keys: Vec<Secret>,
    application_ratchet_keys: Vec<Secret>,
    path_secret: Vec<Secret>,
    commit_secret: CommitSecret,

    // Asymmetric secrets
    path_keys: Vec<HpkePrivateKey>,
    leaf_key_package_bundle: KeyPackageBundle,
}
```

## API

The CRUD key store API is straightforward.
Additionally, the key store allows key generation to make it unnecessary to
generate key material outside of it with the `OpenMlsKeyGenerator` trait.
This is especially interesting for key stores that use hardware backed key storage
that doesn't allow private key retrieval.

- [ ] async? (FK)
- [ ] cache (FK)
- [ ] references vs values(FK)
- [ ] don't export private keys? (FK)

```rust
/// The main Key Store trait
pub trait KeyStoreTrait {
    fn store(&self, k: &impl KeyStoreId, v: &impl KeyStoreValue) -> Result<()>;
    fn read<V: KeyStoreValue>(&self, k: &impl KeyStoreId) -> Result<V>;
    fn update(&self, k: &impl KeyStoreId, v: V) -> Result<()>;
    fn delete(&self, k: &impl KeyStoreId) -> Result<()>;
}

/// Any value that is stored in the key store must implement this trait.
/// In most cases these are the raw bytes of the object.
pub trait KeyStoreValue {
    fn serialize(&self) -> Vec<u8>;
    fn deserialize(raw: &[u8]) -> Self
    where
        Self: Sized;
}

/// Any value that is used as key to index values in the key store mut implement
/// this trait.
pub trait KeyStoreId: Eq {
    fn id(&self) -> KeyStoreIdentifier;
}

/// This crate can be implemented in addition to `OpenMlsKeyStore`
pub trait OpenMlsKeyGenerator {
    fn new_secret(&self, k: impl KeyStoreId, secret_len: usize) -> Result<()>;
    fn new_credential_bundle(
        &self,
        k: impl KeyStoreId,
        c_type: CredentialType,
        scheme: SignatureScheme,
    ) -> Result<()>;
    fn new_key_package_bundle(
        &self,
        k: impl KeyStoreId,
        credential_id: impl KeyStoreId,
        ciphersuite: CiphersuiteName,
        extensions: &[<Box<dyn Extension>],
    ) -> Result<()>;
}
```

We implement a key store, that is backed by a sqlite database for storage.

```rust
pub struct KeyStore {
    sql: RwLock<rusqlite::Connection>;
}

impl OpenMlsKeyStore for KeyStore {
    // ...
}

impl OpenMlsKeyGenerator for KeyStore {
    // ...
}
```
