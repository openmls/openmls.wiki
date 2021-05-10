![](https://img.shields.io/badge/status-wip-orange.svg?style=for-the-badge)

The authorization service implements and checks policies for MLS.
While this is even less defined in the MLS specifications this document describes a solution that is also used in a PoC on top of OpenMLS.

The [Authentication Service](./Identity.md) is responsible for user and device authentication.

The [architecture document](https://messaginglayersecurity.rocks/mls-architecture/draft-ietf-mls-architecture.html#section-2.4.1) currently says the following about authorization:

> Once a client is part of a group, the set of devices controlled by the user can only be altered by an authorized member of the group. This authorization could depend on the application: some applications might want to allow certain other members of the group to add or remove devices on behalf of another member, while other applications might want a more strict policy and allow only the owner of the devices to add or remove them at the potential cost of weaker PCS guarantees.

# Policies
## Add Policy
Only authorized group members are allowed to add other members.

### Group Extension
The group add policy has extension type `0xff00`.

```text
struct {
    opaque identity<0..2^16-1>;
} AuthorizedIdentities;
AuthorizedIdentities identities<1..2^16-1>;
```

## Remove Policy
Only authorized group members are allowed to remove other group members.

### Group Extension
The group remove policy has extension type `0xff00`.

```text
struct {
    opaque identity<0..2^16-1>;
} AuthorizedIdentities;
AuthorizedIdentities identities<1..2^16-1>;
```

# Client

## API

```rust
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

impl AuthorizationService {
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

    /// Check whether a given proposal is valid.
    ///
    /// Note that this call might block for a long time when network requests
    /// are necessary.
    pub fn policy_check(
        &self,
        _request: &ProposalVerificationRequest,
    ) -> Result<VerificationResult> {
        todo!();
    }
}
```
