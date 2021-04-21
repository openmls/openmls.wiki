# Validation steps

 - Syntax validation: This should be mostly covered by the decoding
 - Semantic validation: Checks to make sure a message is valid in a given context (signature verification, epoch number check, etc.)
 - Group policy validation: checks about handshake type, etc.
 - AS/policy validation: Checks to see whether syntactically and semantically correct messages should be adopted or dropped (Is a member allowed to add another member? Is a member allowed to remove another member?)

# Expanded list of validation steps

 - MLSCiphertext:
   - group id must exist (usually checked by the DS already)
   - epoch must be within bounds
   - AAD can be extracted/evaluated
   - attempt decryption -> return MLSPlaintext and go to phase 1b (note that this modifies the SecretTree and is only guaranteed to work once, persistence)
 - MLSPlaintext:
   - Phase 1a (only if it was *not* decrypted from an MLSCiphertext)
     - group id must exist (usually checked by the DS already)
     - epoch must be within bounds
     - content_type must not be application
     - AAD can be extracted/evaluated
     - IFF sender is a group member, membership_tag must be present & successfully validated
   - Phase 1b (only if it was decrypted from an MLSCiphertext)
     - sender_type must be member
   - Phase 2 (following from either phase 1a or 1b)
     - IFF content_type is a commit, confirmation_tag must be present
     - Signature verification: Requires the AS (potentially blocking & persistence step might be required)
     - subsequent steps depend on content_type
 - Content type: Application
 - Content type: Proposal
   - Semantic checks:
     - Add Proposal: Double join
     - Remove Proposal: Ghost removal
     - Update Proposal: Identity must be unchanged
   - Operations like Add, Remove must be validated by AS: (potentially blocking & persistence step might be required)
 - Content type: Commit
   - all proposals (either inline or referenced) must be valid (see Content type: Proposal) potentially blocking & persistence step might be required)
   - Commit must not cover inline Remove proposal (self-removal cannot be committed)
   - Path must be present, unless Commit only covers Add Proposals
   - Path must be the right length
   - Staging step: proposals must be applied to modify the provisional tree 
   - Path must be applied and decrypt correctly
   - New public keys from Path must be verified and match the private keys from the direct path
   - Confirmation tag must be successfully verified

### Syntax validation

 - Valid decoding

### Semantic validation

 - Epoch & group check
 - Valid ciphertext decryption
 - Signature verification
 - Membership tag verification
 - Double join verification
 - Ghost removal verification
 - Update verification

### Group policy validation

 - Check if handshake message type is according to policy

# Message validation lifecycle

### Validation function

The validation function has access to the inner state of a `ManagedGroup` and takes any inbound message from the DS as input. The messages are processed as follows:

#### Application messages

The message is checked and marked as either valid or invalid.

#### Proposals

The message is checked and marked as either valid or invalid. Proposals are stored inside a `ManagedGroup` and only evaluated when a Commit message is processed.

#### Commits

The message is checked and marked as either valid, invalid or pending validation. If the Commit message covers proposals that require validation by the AS, a `PendingValidationMessage` type message is returned. The list of operations in that message covers all relevant proposals that were previously received in the current epoch.
```
impl ManagedGroup {
    ...
    fn validate(&mut self, mls_message: MlsMessage) -> EvaluatedMessage { ... }
    ...
}

enum MlsMessage {
    Plaintext(MlsPlaintext),
    Ciphertext(MlsCiphertext),
}

enum EvaluatedMessage {
    ValidMessage(ValidPlaintextMessage),
    PendingValidation(PendingValidationMessage),
    InvalidMessage(InvalidMessageDetails),
}
```

### Valid messages

Valid messages are either automatically valid if they passed all checks, or can be converted from `PendingValidationMessage` by manual validation.

`struct ValidPlaintextMessage(MlsPlaintext)`

### Messages pending validation

Messages are marked as pending validation if input from the AS is required.

```
struct PendingValidationMessage {
    message: MlsPlaintext,
    operations: Vec<OperationType>,
}

impl PendingValidationMessage {
    fn validate(&self) -> ValidPlaintextMessage { ... }
}

enum OperationType {
    Add(AddOperation),
    Remove(RemoveOperation),
    Join(JoinOperation),
    Leave(LeaveOperation),
    Psk(PskOperation),
}

struct AddOperation { ... }
...
```

### Invalid messages

Messages that didn't pass the syntactic & semantic checks are marked as invalid with a reason for their invalidity.

```
struct InvalidMessageDetails {
    sender: Option<Sender>,
    reason: InvalidMessageReason,
}

enum InvalidMessageReason {
    InvalidGroup,
    InvalidGeneration,
    InvalidCiphertext,
    InvalidSignature,
    InvalidMembershipTag,
    DoubleJoin,
    GhostRemoval,
    InvalidUpdate,
    ...
}
```