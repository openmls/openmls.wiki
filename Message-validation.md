# Validation steps

## Syntax validation

Syntax validation for incoming messages is done while decoding serialized messages. The TLS codec used for MLS messages is length-based, which ensures that all serialized content will be evaluated and malformed messages can be detected right away.

## Semantic validation

During the semantic validation phase, messages and their content are checked to determine if they are valid in a given context.

## Group policy validation

TBD.

## Authorization

During this phase applications using OpenMLS can inspect incoming Commit messages and determine if the covered proposals are according to the application-specific authorization policy (e.g. not all members of a group have the right to add/remove other members).

## Detailed list of validation steps

**Semantic validation of message framing**
 - [ ] ValSem1 Wire format
 - [ ] ValSem2 Group id
 - [ ] ValSem3 Epoch
 - [ ] ValSem4 Sender: Member: check the sender points to a non-blank leaf
 - [ ] ValSem5 Application messages must use ciphertext
 - [ ] ValSem6 Ciphertext: decryption needs to work
 - [ ] ValSem7 Membership tag presence
 - [ ] ValSem8 Membership tag verification
 - [ ] ValSem9 Confirmation tag presence
 - [ ] ValSem10 Signature verification

**Semantic validation of proposals covered by a Commit**
 - [ ] ValSem100 Add Proposal: Identity in proposals must be unique among proposals
 - [ ] ValSem101 Add Proposal: Signature public key in proposals must be unique among proposals
 - [ ] ValSem102 Add Proposal: HPKE init key in proposals must be unique among proposals
 - [ ] ValSem103 Add Proposal: Identity in proposals must be unique among existing group members
 - [ ] ValSem104 Add Proposal: Signature public key in proposals must be unique among existing group members
 - [ ] ValSem105 Add Proposal: HPKE init key in proposals must be unique among existing group members
 - [ ] ValSem106 Add Proposal: required capabilities
 - [ ] ValSem107 Remove Proposal: Removed member must be unique among proposals
 - [ ] ValSem108 Remove Proposal: Removed member must be an existing group member
 - [ ] ValSem109 Update Proposal: Identity must be unchanged between existing member and new proposal
 - [ ] ValSem110 Update Proposal: HPKE init key must be unique among existing members

**Commit message validation**
 - [ ] ValSem200 Commit must not cover inline self Remove proposal
 - [ ] ValSem201 Path must be present, if Commit contains Removes or Updates
 - [ ] ValSem202 Path must be the right length
 - [ ] ValSem203 Path secrets must decrypt correctly
 - [ ] ValSem204 Public keys from Path must be verified and match the private keys from the direct path
 - [ ] ValSem205 Confirmation tag must be successfully verified

## Required Capabilities
### Config check
- `config::mod::check_required_capabilities_support` ensure that OpenMLS supports the list of required capabilities

### KeyPackages
- `KeyPackage::validate_required_capabilities` Check that all extensions that are required, are supported by this key package.

Also see #549

# API

```rust
impl ManagedGroup {
  fn parse_message(&mut self, incoming_message: MlsMessageIn) -> Result<UnverifiedMessage, ManagedGroupError> {
    /*
        High level checks:
         - epoch must be within bounds
         - IFF content_type is application, wire_format must be ciphertext
         - AAD can be extracted/evaluated
         - decryption
         - IFF content_type is a commit, confirmation_tag must be present
         - IFF sender_type is member, membership tag must be present
     */
  }
  
  fn process_unverified_message(&self, unverified_message: UnverifiedMessage, signature_key: Option<&SignaturePublicKey>) -> Result<ProcessedMessage, ManagedGroupError> {
    /*
         - IF sender_type is member, membership_tag must be valid
         - Signature verification, either with leaf key or optional parameter
         - IF Commit:
           - Extract all inline & pending proposals
         - Semantic validation of all proposals
           - IF Add Proposal: Double join check
           - IF Remove Proposal: Ghost removal check
           - IF Update Proposal: Identity must be unchanged
         - IF Commit:
           - Commit must not cover inline self Remove proposal
           - Path must be present, if Commit contains Removes or Updates
           - Path must be the right length
           - Staging step: proposals must be applied to modify the provisional tree
           - Path must be applied and decrypt correctly
           - New public keys from Path must be verified and match the private keys from the direct path
           - Confirmation tag must be successfully verified
     */
  }
  
  fn store_pending_proposal(&mut self, pending_proposal: PendingProposal) -> () {
  /*
   - Store proposal in pending proposal list
  */
  }
  
  fn merge_staged_commit(&mut self, staged_commit: StagedCommit, psks: &[Psks]) -> Result<(), ManagedGroupError> {
    /*
     - Merge staged Commit values into the internal group stage
    */
  }
}

enum MlsMessage {
  Ciphertext(MlsCiphertext),
  Plaintext(MlsPlaintext),
}

impl UnverifiedMessage {
  fn aad(&self) -> &[u8] {}
  fn credential(&self) -> &Credential {}
}

enum ProcessedMessage {
  ApplicationMessage(Vec<u8>),
  ProposalMessage(PendingProposal),
  StagedCommitMessage(StagedCommit),
}

enum PendingProposal {
  Add(PendingAddProposal),
  Remove(PendingRemoveProposal),
  Update(PendingRemoveProposal),
  Psk(PendingPskProposal),
}

impl StagedCommit {
  fn adds(&self) -> &[PendingAddProposal] {}
  fn removes(&self) -> &[PendingRemoveProposal] {}
  fn updates(&self) -> &[PendingUpdate] {}
  fn psks(&self) -> &[PendingPskProposal] {}
}
```

## Example API usage

```rust
// Parse either MlsPlaintext or MlsCiphertext
let unverified_message = group.pares_message(mls_message).expect("E1"); 

// Inspect AAD (optional)
if unverified_message.aad() == &[1, 2, 3] {}

// Inspect credential and fetch signature key from AS (optional)
let signature_key = AuthenticationService::get_key(unverified_message.credential());

let processed_message = group.process_unverified_message(unverified_message, Some(signature_key)).expect("E2");

match processed_message {
  ApplicationMessage(bytes) => {
    // Do something with application message.
    // No further interaction with the group is needed.
  },
  ProposalMessage(pending_proposal) => {
    // We can optionally inspect the proposal before we store it in the group:
    match &pending_proposal {
      Add(pending_add_proposal) => {
        // Do a policy check on that proposal
      },
      // Other types of proposals
      _ => {},
    }
    // After the optional inspection we store the pending proposal in the group
    group.store_pending_proposal(pending_proposal);
  }
  StagedCommitMessage(staged_commit) => {
    // We can optionally inspect all proposals covered by the Commit message before we merge it into the group:
    for add_proposal in &staged_commit.adds() {
      // Inspect add proposals here
    }
    // Inspect PSKs and get them from a store:
    let psks = staged_commit.psks.iter().map(|p| PskStore::fetch_psk(p)).collect();
    // Merge the staged commit into the group
    group.merge_staged_commit(staged_commit, psks).expect("E3");
  }
}
```

