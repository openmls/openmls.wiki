## PSKs
### External PSK
 - [x] Positive test when injecting an `ExternalPsk` in an epoch that also contains an add
 - [ ] Negative test for the above (drop the PSK proposal in `apply_commit` and `new_from_welcome`)
 - [ ] Negative test by passing the wrong value for the PSK