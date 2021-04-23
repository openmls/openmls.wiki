Identity & Authentication Service
---

The MLS protocol and architecture specification leave the identity problem open to the application to solve.
This document describes one option to solve the identity problem, which is also used for a proof of concept MLS service based on OpenMLS (TODO: link).

We do not consider X.509 credentials here but only basic credentials (with extensions).
Basic credentials are [defined as follows](https://messaginglayersecurity.rocks/mls-protocol/draft-ietf-mls-protocol.html#name-credentials):

```
// See RFC 8446 and the IANA TLS SignatureScheme registry
uint16 SignatureScheme;

struct {
    opaque identity<0..2^16-1>;
    SignatureScheme signature_scheme;
    opaque signature_key<0..2^16-1>;
} BasicCredential;
```

The [architecture document](https://messaginglayersecurity.rocks/mls-architecture/draft-ietf-mls-architecture.html#name-authentication-service) further describes the authentication service as providing "credential binding an identity to a signature key" and a "directory server which provides the key for a given identity".

This document describes a potential implementation of the authentication server.

## Open Questions
- [ ] Use basic credentials or define new ones?
- [ ] This is a minimal working system, do we want something bigger?
- [ ] The chain is explicit in the API right now, we could make this more generic/abstract
- [ ] Do we want additional user level keys?
- [ ] Do we want to add more user-to-user verification mechanisms from the start?

**System Architecture**
![System Architecture](./static/architecture.svg)

# Components

## Core
A core library crate implements the core of the identity system and is used in the client, service, and resolver crates.

## Client
A client library crate implements all necessary functionality for clients to handle identities and authentication.

### API

```rust
type Identity = Vec<u8>;
type PublicKey = Vec<u8>;
type Result<T> = std::result::Result<T, Error>;

pub enum Error {}

#[derive(Default)]
pub struct AuthenticationService {
    add_proposal_policy: AddProposalPolicy,
    remove_proposal_policy: RemoveProposalPolicy,
}

pub enum VerificationResult {
    Valid,
    Invalid,
}

#[derive(Default)]
pub struct AddProposalPolicy {}

#[derive(Default)]
pub struct RemoveProposalPolicy {}

pub struct VerifyAddProposal {}

pub struct VerifyRemoveProposal {}

pub enum ProposalVerificationRequest {
    VerifyAddProposal(VerifyAddProposal),
    VerifyRemoveProposal(VerifyRemoveProposal),
}

impl AuthenticationService {
    /// Initialise the authentication service.
    pub fn new() -> Self {
        Self::default()
    }

    /// Set a policy for add proposal
    pub fn set_add_proposal_policy(&mut self, policy: AddProposalPolicy) {
        self.add_proposal_policy = policy;
    }

    /// Set a policy for remove proposal
    pub fn set_remove_proposal_policy(&mut self, policy: RemoveProposalPolicy) {
        self.remove_proposal_policy = policy;
    }

    /// Get the public key to verify content signed by `id`.
    pub fn verification_key(_id: &Identity) -> Result<PublicKey> {
        todo!();
    }

    /// Check whether a given proposal is valid.
    pub fn policy_check(
        &self,
        _request: &ProposalVerificationRequest,
    ) -> Result<VerificationResult> {
        todo!();
    }
}
```

## Service
A service binary crate is a server implementation that is used for identity storage and retrieval.
Clients interact with the service to store identity documents.
The resolver is used to lookup and retrieve identity.

## Resolver
The resolver crate is a server that resolves identity identifiers to identity documents.
Clients query the resolver with identifiers in order to retrieve identity documents.
This can be seen as the server frontend of the authentication server.

### API
```protobuf
service Resolver {
    rpc Resolve (ResolveRequest) returns (Resolution);
}

message ResolveRequest {
    string id = 1;
    // If start != 0, only blocks >= start will be returned
    uint32 start = 2;
}

message AddDevice {
    uint16 version = 1;
    string device_name = 2;
    string device_id = 3;
    bytes public_key = 4;
    uint16 algorithm = 5;
}

message RemoveDevice {
    uint16 version = 1;
    string device_id = 2;
}

message IdBlock {
    uint16 version = 1;
    string display_name = 2;
    string user_id =3;
    uint64 timestamp = 4;
    uint64 sequence_number = 4;
    bytes previous_block_hash = 5;
    enum BlockType {
        AddDevice = 0;
        RemoveDevice = 1;
    }
    BlockType block_type = 6;
    // Empty unless block_type == AddDevice
    repeat AddDevice = 7;
    // Empty unless block_type == RemoveDevice
    repeat RemoveDevice = 8;
    bytes signature = 9;
    string signer_id = 10;
}

message IdDocument {
    string id = 1;
    uint64 start = 2;
    uint64 timestamp = 3;
    repeated IdBlock = 4;
}

message Resolution {
    IdDocument id_document = 1;
}
```

## Chains
A chains library crate allows for multi-device authentication and making identity changes auditable.
It provides a ledger that tracks user devices, keys, and identities.

### Validity
Before using a chain it must be validated.
The first block in each chain must be an `AddDevice` block adding the first device.
This is the trust anchor.
Trust into this first block must be established in [another way](#cryptographic-identity).

To consider any other block valid the following must hold:
* the `signature` on the block is valid and by a trusted signer
* the `timestamp`, `sequence_numer`, and `previous_block_hash` must be correct

# Levels of Identity
On each level identity might be something else.
We therefore define identities for each level here.

## Display Identity
This is what the users actually see.
The display identity is a UTF-8 string that is shown to the user.
It is the primary identity indicator for the user.

### User Identity
This will commonly look as follows `user_name@domain` where the `user_name` can be freely chosen and changed by the user and the `domain` is the authority used to register the user.

### Device Identity
Every device gets a display identity as well.
It is a freely chosen UTF-8 encoded string.

## System Identity
The system identifies users and devices by unique UUIDs and the domain.

### User Identity
While the user sees `user_name@domain` the system will use `uuid@domain` internally.

### Device Identity
While the user sees the device name string the system uses a device UUID.

## Cryptographic Identity
There are two different authentications that have to be achieved with the cryptographic identities:
i) MLS signature verification
ii) user-to-user authentication

### MLS signature verification
In order to verify signatures in MLS the basic credential has to be valid and the client must trust the public key in the credential.
The basic credential can be mapped to an `AddDevice` block with

* `identity := device_id`
* `signature_scheme := algorithm`
* `signature_key := public_key`

A signature is considered valid if the signature is valid and the [identity is trusted](#identit-tryst).

### User-to-user authentication
In order to establish trust into an identity the user has to verify the identity of the other users.
This comes down to setting a trusted flag for a user on a client.
Initially this will be only trusted or untrusted.
Trust into another user is equivalent to trust into the first device public key of the users chain as well as a valid chain.

#### Manual verification
If no other system is in place, the user can manually verify the public of the first device.

#### Third party signature
An `AddDevice` block can be signed by a third party that is trusted by the user.

### Identity Trust
An identity must be trusted in order for the signature verification to go through.
An identity is trusted if it is part of a chain that is trusted by the user.
