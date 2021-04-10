# Validation steps

 - Syntax validation: This should be mostly covered by the decoding
 - Semantic validation: Checks to make sure a message is valid in a given context (signature verification, epoch number check, etc.)
 - Group policy validation: checks about handshake type, etc.
 - AS/policy validation: Checks to see whether syntactically and semantically correct messages should be adopted or dropped (Is a member allowed to add another member? Is a member allowed to remove another member?)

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