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
pub trait KeyStoreTrait: Send + Sync {
    fn store(&self, k: &impl KeyStoreId, v: &impl KeyStoreValue) -> Result<()>
    where
        Self: Sized;
    fn read<V: KeyStoreValue>(&self, k: &impl KeyStoreId) -> Result<V>
    where
        Self: Sized;
    fn update(&self, k: &impl KeyStoreId, v: &impl KeyStoreValue) -> Result<()>
    where
        Self: Sized;
    fn delete(&self, k: &impl KeyStoreId) -> Result<()>
    where
        Self: Sized;
}

/// Any value that is stored in the key store must implement this trait.
/// In most cases these are the raw bytes of the object.
pub trait KeyStoreValue {
    fn serialize(&self) -> Result<Vec<u8>>;
    fn deserialize(raw: &mut [u8]) -> Result<Self>
    where
        Self: Sized;
}

/// Any value that is used as key to index values in the key store mut implement
/// this trait.
pub trait KeyStoreId: Eq {
    fn id(&self) -> Result<KeyStoreIdentifier>
    where
        Self: Sized;
}

// === Crypto traits === //

/// Check whether the key store supports certain functionality.
pub trait Supports {
    fn symmetric_key_types(&self) -> Vec<SymmetricKeyType>
    where
        Self: Sized;
    fn asymmetric_key_types(&self) -> Vec<AsymmetricKeyType>
    where
        Self: Sized;
}

/// Generate keys.
pub trait GenerateKeys: Hash {
    fn new_secret(
        &self,
        key_type: SymmetricKeyType,
        status: Status,
        k: &impl KeyStoreId,
        label: &[u8],
    ) -> Result<()>;
    fn new_key_pair(
        &self,
        key_type: AsymmetricKeyType,
        status: Status,
        label: &[u8],
    ) -> Result<(PublicKey, PrivateKeyId)>;
}

/// Hashing
pub trait Hash {
    type StatefulHasher;

    /// Single-shot hash
    fn hash(&self, hash: HashType, data: &[u8]) -> Result<Vec<u8>>;

    /// Get a stateful hasher object for the streaming API.
    fn hasher(&self, hash: HashType) -> Result<Self::StatefulHasher>
    where
        Self: Sized;
}

/// Streaming API for hashing
pub trait Hasher {
    fn update(&mut self, data: &[u8]) -> Result<()>;
    fn finish(&mut self) -> Result<Vec<u8>>;
}

/// HKDF
pub trait HkdfDerive {
    /// HKDF extract
    /// Panics if not implemented.
    /// This can also be used to compute an HMAC.
    /// ☣️ **NOTE** that this returns secret key material.
    fn extract(&self, _hash: HashType, _ikm: &impl KeyStoreId, _salt: &[u8]) -> Result<Secret> {
        unimplemented!();
    }

    /// HKDF expand
    /// Panics if not implemented.
    /// ☣️ **NOTE** that this returns secret key material.
    fn expand(
        &self,
        _hash: HashType,
        _prk: &impl KeyStoreId,
        _info: &[u8],
        _out_len: usize,
    ) -> Result<Secret> {
        unimplemented!();
    }

    /// HKDF
    /// Compute HKDF on the input and store it with the `okm` id.
    /// This is the only function that must be implemented.
    fn hkdf(
        &self,
        hash: HashType,
        ikm: &impl KeyStoreId,
        salt: &[u8],
        info: &[u8],
        out_len: usize,
        okm: &impl KeyStoreId,
    ) -> Result<()>;

    /// HKDF
    /// Panics if not implemented.
    /// ☣️ **NOTE** that this returns secret key material.
    fn hkdf_export(
        &self,
        _hash: HashType,
        _ikm: &impl KeyStoreId,
        _salt: &[u8],
        _info: &[u8],
        _out_len: usize,
    ) -> Result<Secret> {
        unimplemented!();
    }
}

/// AEAD
pub trait Seal {
    fn seal(
        &self,
        aead: AeadType,
        key_id: &impl KeyStoreId,
        msg: &[u8],
        aad: &[u8],
        nonce: &[u8],
    ) -> Result<Ciphertext>;
}
pub trait Open {
    fn open(
        &self,
        aead: AeadType,
        key_id: &impl KeyStoreId,
        cipher_text: &Ciphertext,
        aad: &[u8],
        nonce: &[u8],
    ) -> Result<Plaintext>;
}

/// HPKE
/// Note that his trait only holds a very limited subset of HPKE.
/// Only single-shot, base-mode HPKE is supported for now.
pub trait HpkeSeal {
    /// Encrypt the `payload` to the public key stored for `key_id`.
    fn seal(
        &self,
        kdf: HpkeKdfType,
        aead: AeadType,
        key_id: &impl KeyStoreId,
        info: &[u8],
        aad: &[u8],
        payload: &[u8],
    ) -> Result<(Vec<u8>, KemOutput)>;

    /// Encrypt the `payload` to the public `key`.
    fn seal_to_pk(
        &self,
        kdf: HpkeKdfType,
        aead: AeadType,
        key: &PublicKey,
        info: &[u8],
        aad: &[u8],
        payload: &[u8],
    ) -> Result<(Vec<u8>, KemOutput)>;

    /// Encrypt the secret stored for `secret_id` to the public key stored for `key_id`.
    fn seal_secret(
        &self,
        kdf: HpkeKdfType,
        aead: AeadType,
        key_id: &impl KeyStoreId,
        info: &[u8],
        aad: &[u8],
        secret_id: &impl KeyStoreId,
    ) -> Result<(Vec<u8>, KemOutput)>;

    /// Encrypt the secret stored for `secret_id` to the public `key`.
    fn seal_secret_to_pk(
        &self,
        kdf: HpkeKdfType,
        aead: AeadType,
        key: &PublicKey,
        info: &[u8],
        aad: &[u8],
        secret_id: &impl KeyStoreId,
    ) -> Result<(Vec<u8>, KemOutput)>;
}

pub trait HpkeOpen {
    /// Open an HPKE `cipher_text` with the private key of the given `key_id`.
    fn open_with_sk(
        &self,
        kdf: HpkeKdfType,
        aead: AeadType,
        key_id: &impl KeyStoreId,
        cipher_text: &[u8],
        kem: &KemOutput,
        info: &[u8],
        aad: &[u8],
    ) -> Result<Plaintext>;
}

/// XXX: We really only need the KEM type here. But hpke-rs needs all of it
pub trait HpkeDerive {
    /// Derive a new HPKE keypair from the secret at `ikm_id`.
    fn derive_key_pair(
        &self,
        kem: HpkeKemType,
        kdf: HpkeKdfType,
        aead: AeadType,
        ikm_id: &impl KeyStoreId,
        private_key_id: &impl KeyStoreId,
        label: &[u8],
    ) -> Result<PublicKey>;
}

pub trait Sign {
    fn sign(
        &self,
        key_id: &impl KeyStoreId,
        payload: &[u8],
        hash: impl Into<Option<HashType>>,
    ) -> Result<Signature>;
}

pub trait Verify {
    fn verify(&self, key_id: &impl KeyStoreId, signature: &Signature, payload: &[u8])
        -> Result<()>;
    fn verify_with_pk(&self, key: &PublicKey, signature: &Signature, payload: &[u8]) -> Result<()>;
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

...
```

### Usage
To understand how the APIs are used we show here how the MLS functionality can be implemented with it.

```rust
let (pk, sk_id) = ks
        .new_key_pair(
            AsymmetricKeyType::KemKey(KemKeyType::X25519),
            Status::Hidden,
            b"hidden x25519 key pair",
        )
        .expect("Error generating x25519 key pair");
    let err: Result<PrivateKey> = ks.read(&sk_id);
    assert_eq!(err.err(), Some(Error::ForbiddenExtraction));

    let (ct, enc) = ks
        .seal_to_pk(
            HpkeKdfType::HkdfSha256,
            AeadType::Aes128Gcm,
            &pk,
            b"info string",
            b"test aad",
            b"HPKE test payload",
        )
        .expect("Error sealing to PK");

    let msg = ks
        .open_with_sk(
            HpkeKdfType::HkdfSha256,
            AeadType::Aes128Gcm,
            &sk_id,
            &ct,
            &enc,
            b"info string",
            b"test aad",
        )
        .expect("Error opening HPKE.");
    assert_eq!(msg.as_slice(), b"HPKE test payload");
```
