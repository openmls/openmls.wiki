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

There are three different API traits.
The CRUD key store API is straightforward (`StoreKeys`).
The key store allows key generation to make it unnecessary to generate key material outside of it with the `GenerateKeys` trait.
Key stores that don't expose private key material can further implement the crypto traits.

This is especially interesting for key stores that use hardware backed key storage
that doesn't allow private key retrieval.

```rust
/// The main Key Store trait
pub trait KeyStoreTrait {
    fn store(&self, k: &impl KeyStoreId, v: &impl KeyStoreValue) -> Result<()>;
    fn read<V: KeyStoreValue>(&self, k: &impl KeyStoreId) -> Result<V>;
    fn update(&self, k: &impl KeyStoreId, v: &impl KeyStoreValue) -> Result<()>;
    fn delete(&self, k: &impl KeyStoreId) -> Result<()>;
}

/// This private module is used to hide functionality of public traits.
pub(crate) mod private {
    use crate::Result;

    #[doc(hidden)]
    pub trait PrivateKeyStoreValue {
        fn serialize(&self) -> Vec<u8>;
        fn deserialize(raw: &[u8]) -> Result<Self>
        where
            Self: Sized;
    }
}

/// Any value that is stored in the key store must implement this trait.
/// In most cases these are the raw bytes of the object.
pub trait KeyStoreValue: private::PrivateKeyStoreValue {}

/// Any value that is used as key to index values in the key store mut implement
/// this trait.
pub trait KeyStoreId: Eq {
    fn id(&self) -> KeyStoreIdentifier;
}

// === Crypto traits === //

/// Check whether the key store supports certain functionality.
pub trait Supports {
    fn secret_generation(&self) -> Vec<SymmetricKeyType>;
    fn key_pair_generation(&self) -> Vec<AsymmetricKeyType>;
}

/// Generate keys.
pub trait GenerateKeys {
    fn new_secret(&self, k: &impl KeyStoreId, secret_len: usize) -> Result<()>;
    fn new_key_pair<P>(&self, k: &impl KeyStoreId, key_type: AsymmetricKeyType) -> Result<P>;
}

/// HKDF
pub trait HkdfDerive {
    /// HKDF extract
    /// Panics if not implemented.
    /// This can also be used to compute an HMAC.
    /// ☣️ **NOTE** that this returns secret key material.
    fn extract(&self, _ikm: &impl KeyStoreId, _salt: &[u8]) -> Secret {
        unimplemented!();
    }

    /// HKDF expand
    /// Panics if not implemented.
    /// ☣️ **NOTE** that this returns secret key material.
    fn expand(&self, _prk: &impl KeyStoreId, _info: &[u8], _out_len: usize) -> Secret {
        unimplemented!();
    }

    /// HKDF
    /// Compute HKDF on the input and store it with the `okm` id.
    /// This is the only function that must be implemented.
    fn hkdf(
        &self,
        ikm: &impl KeyStoreId,
        salt: &[u8],
        info: &[u8],
        out_len: usize,
        okm: &impl KeyStoreId,
    );

    /// HKDF
    /// Panics if not implemented.
    /// ☣️ **NOTE** that this returns secret key material.
    fn hkdf_export(
        &self,
        _ikm: &impl KeyStoreId,
        _salt: &[u8],
        _info: &[u8],
        _out_len: usize,
    ) -> Secret {
        unimplemented!();
    }
}

/// AEAD
pub trait Aead {
    fn seal(
        aead: AeadType,
        key_id: &impl KeyStoreId,
        msg: &[u8],
        aad: &[u8],
        nonce: &[u8],
    ) -> Result<Ciphertext>;
    fn open(
        aead: AeadType,
        key_id: &impl KeyStoreId,
        cipher_text: &[u8],
        aad: &[u8],
        nonce: &[u8],
    ) -> Result<Plaintext>;
}

/// HPKE
pub trait Hpke {
    /// Encrypt the `payload` to the public key stored for `key_id`.
    fn seal(
        hpke: hpke::Hpke,
        key_id: &impl KeyStoreId,
        info: &[u8],
        aad: &[u8],
        payload: &[u8],
    ) -> Result<(Ciphertext, KemOutput)>;

    /// Encrypt the `payload` to the public `key`.
    fn seal_to_pk(
        hpke: hpke::Hpke,
        key: &PublicKey,
        info: &[u8],
        aad: &[u8],
        payload: &[u8],
    ) -> Result<(Ciphertext, KemOutput)>;

    /// Encrypt the secret stored for `secret_id` to the public key stored for `key_id`.
    fn seal_secret(
        hpke: hpke::Hpke,
        key_id: &impl KeyStoreId,
        info: &[u8],
        aad: &[u8],
        secret_id: &impl KeyStoreId,
    ) -> Result<(Ciphertext, KemOutput)>;

    /// Encrypt the secret stored for `secret_id` to the public `key`.
    fn seal_secret_to_pk(
        hpke: hpke::Hpke,
        key: &PublicKey,
        info: &[u8],
        aad: &[u8],
        secret_id: &impl KeyStoreId,
    ) -> Result<(Ciphertext, KemOutput)>;

    /// Open an HPKE `cipher_text` with the private key of the given `key_id`.
    fn open(
        hpke: hpke::Hpke,
        key_id: &impl KeyStoreId,
        cipher_text: &Ciphertext,
        kem: &KemOutput,
        info: &[u8],
        aad: &[u8],
    ) -> Result<Plaintext>;

    /// Derive a new HPKE keypair from the secret at `ikm_id`.
    fn derive_key_pair(hpke: hpke::Hpke, ikm_id: &impl KeyStoreId) -> Result<()>;
}
```

We implement a key store, that is backed by a sqlite database for storage.

```rust
pub struct KeyStore {
    sql: rusqlite::Connection;
}

impl StoreKeys for KeyStore {
    // ...
}

impl GenerateKeys for KeyStore {
    // ...
}
```
