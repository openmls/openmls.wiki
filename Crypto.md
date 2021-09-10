![](https://img.shields.io/badge/status-wip-orange.svg?style=for-the-badge)

This document describes the cryptography ecosystem used by OpenMLS.
The main goal is to allow OpenMLS to use different key stores and crypto provider.

## Algorithm Identifiers

[![crypto-types][crypto-types]][crypto-types-link]

This crate defines common algorithm identifiers for crypto algorithms.
This makes it easier to create interoperable implementations.

## Crypto Traits

[![openmls-crypto][openmls-crypto]][openmls-crypto-link]

Defining traits that work for every use case is difficult.
Instead of defining general purpose crypto traits we define a set of OpenMLS crypto traits that gives APIs for all cryptographic operations performed in MLS.
The crate uses the algorithm identifiers defined above.

The traits implement the following operations:

- AEAD seal and open
- Hashing (stateless and stateful)
- HKDF
- HPKE seal and open
- Key generation
- Signature generation and verification

### Implementations

#### Evercrypt

[![evercrypt][evercrypt]][evercrypt-link]

The evercrypt Rust crate implements the OpenMLS crypto traits for the algorithm identifiers for

- AEAD
- Hashing
- Key generation
- Signatures

See `evercrypt-rs/src/openmls_crypto.rs` for details.

These evercrypt functions are currently used by OpenMLS:

```
SignatureMode
random_vec
hkdf_extract
hkdf_expand
AeadMode
random_array
DigestMode
HmacMode
hash
digest_size
aead_tag_size
aead_key_size
AeadError
aead_encrypt
aead_decrypt
SignatureError
signature_key_gen
p256_ecdsa_random_nonce
sign
```

#### HPKE

[![hpke][hpke]][hpke-link]

The hpke-rs Rust crate implements the OpenMLS crypto traits for the algorithm identifiers for

- HPKE

## Key store

[![key-store][key-store]][key-store-link]

### Implementations

#### Evercrypt SQLite

[![evercrypt][evercrypt]][evercrypt-link]

This evercrypt crate implements a sqlite-based key store (`evercrypt-rs/src/sqlite_key_store.rs`).

[//]: # "badges"
[openmls-crypto]: https://img.shields.io/badge/git-openmls_crypto-blue?style=for-the-badge&logo=github
[openmls-crypto-link]: https://github.com/openmls/crypto
[key-store]: https://img.shields.io/badge/git-key_store-blue?style=for-the-badge&logo=github
[key-store-link]: https://github.com/franziskuskiefer/key-store-rs/tree/reorg
[evercrypt]: https://img.shields.io/badge/git-evercrypt-green?style=for-the-badge&logo=github
[evercrypt-link]: https://github.com/franziskuskiefer/evercrypt-rust/tree/openmls-keystore
[crypto-types]: https://img.shields.io/badge/git-algorithm_identifiers-blue?style=for-the-badge&logo=github
[crypto-types-link]: https://github.com/franziskuskiefer/algorithm-identifiers-rs/
[hpke]: https://img.shields.io/badge/git-hpke-blue?style=for-the-badge&logo=github
[hpke-link]: https://github.com/franziskuskiefer/hpke-rs/tree/openmls-crypto
