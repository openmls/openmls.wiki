![](https://img.shields.io/badge/status-implemented-yellow.svg?style=for-the-badge)

This document describes the cryptography ecosystem used by OpenMLS.
The main goal is to allow OpenMLS to use different implementations for its cryptographic primitives and persistence.
This should make it possible to plug in anything from [WebCrypto] to secure enclaves.

## The OpenMlsCryptoProvider

The [`OpenMlsCryptoProvider`] trait defines the functionality a crypto provider has to support when used in OpenMLS.

[![crypto-provider][crypto-provider]][crypto-provider-link]

This trait combines three sub-traits for different purposes.
Some OpenMLS APIs require only one of these sub-traits.

### OpenMlsCrypto

Defining traits that work for every use case is difficult.
Instead of defining general purpose crypto traits we define a set of OpenMLS crypto traits that gives APIs for all cryptographic operations performed in MLS.

The traits implement the following operations:

- AEAD seal and open
- Hashing (stateless and stateful)
- HKDF
- HPKE seal and open
- Key generation
- Signature generation and verification

### OpenMlsRand

OpenMLS requires randomness for key generation and random identifiers.
While there is the commonly used [rand crate] not all implementation use this.
OpenMLS therefore defines it's own randomness trait that needs to be implemented by an OpenMLS crypto provider.
It simply needs to implement two functions to generate cryptographically secure randomness and store it into an array or vector.

### OpenMlsKeyStore

Because OpenMLS needs to store a lot of different key material and should be able to accommodate HSMs and secure enclaves that don't allow extracting keys, a key store API is provided that allows storing and retrieving key material.

**NOTE:** Right now key material need to be extractable from the key store. This will change in future.

## OpenMLS Types

[![openmls-types][openmls-types]][openmls-types-link]

In addition to the trait definitions the `openmls_traits` crate defines a set of types used by the traits such as algorithm identifiers.

# Implementations

Because implementing the [`OpenMLSCryptoProvider`] is challenging, requires tremendous care, and the average OpenMLS consumer does not want (or should) do, we provide two implementations that can be used.

## Rust Crypto Provider

[![rustcrypto][rustcrypto]][rustcrypto-link]

The go-to default at the moment is an implementation using common, native Rust crypto implementations.

## Evercrypt Provider

[![evercrypt][evercrypt]][evercrypt-link]

In addition to the Rust Crypto Provider there's the Evercrypt provider that uses the formally verified HACL\*/Evercrypt library.

Note that this provider does not work equally well on all platforms yet.

### HPKE

[![hpke][hpke]][hpke-link]

The hpke-rs crate is used in both providers for HPKE functionality.

### Key store

[![key-store][key-store]][key-store-link]

Both provider use the same memory key store implementation.

# Implementation Notes

It is not necessary to implement all sub-traits if one functionality is missing.
If you want to use a persisting key store for example, it is sufficient to do a new implementation of the key store trait and combine it with one of the provided crypto and randomness trait implementations.

[//]: # "badges"
[openmls-crypto]: https://img.shields.io/badge/git-openmls_crypto-blue?style=for-the-badge&logo=github
[openmls-crypto-link]: https://github.com/openmls/crypto
[key-store]: https://img.shields.io/badge/git-memory_key_store-blue?style=for-the-badge&logo=github
[key-store-link]: https://github.com/openmls/openmls/tree/main/memory_keystore
[evercrypt]: https://img.shields.io/badge/git-evercrypt-green?style=for-the-badge&logo=github
[evercrypt-link]: https://github.com/openmls/openmls/tree/main/evercrypt_backend
[rustcrypto]: https://img.shields.io/badge/git-rust_crypto-green?style=for-the-badge&logo=github
[rustcrypto-link]: https://github.com/openmls/openmls/tree/main/openmls_rust_crypto
[openmls-types]: https://img.shields.io/badge/git-openmls_types-blue?style=for-the-badge&logo=github
[openmls-types-link]: https://github.com/openmls/openmls/blob/main/traits/src/types.rs
[hpke]: https://img.shields.io/badge/git-hpke-blue?style=for-the-badge&logo=github
[hpke-link]: https://github.com/franziskuskiefer/hpke-rs/tree/openmls-crypto
[crypto-provider]: https://img.shields.io/badge/git-openmls_crypto_provider-blue?style=for-the-badge&logo=github
[crypto-provider-link]: https://github.com/openmls/openmls/blob/main/traits
[//]: # "links"
[webcrypto]: https://www.w3.org/TR/WebCryptoAPI/
[`openmlscryptoprovider`]: https://github.com/openmls/openmls/blob/main/traits/src/traits.rs
[`openmlscrypto`]: https://github.com/openmls/openmls/blob/main/traits/src/crypto.rs
[`openmlskeystore`]: https://github.com/openmls/openmls/blob/main/traits/src/key_store.rs
[`openmlsrand`]: https://github.com/openmls/openmls/blob/main/traits/src/random.rs
[openmls types]: https://github.com/openmls/openmls/blob/main/traits/src/types.rs
[rand crate]: https://crates.io/crates/rand
