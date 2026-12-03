# Research draft: native reward replay fast path

This is an experimental proposal for maintainer review, based on upstream commit 1c88a49d6ca71904d8d8c2afa9c7fe56b5ba59e9 (v0.1.0-rc27). It is consensus-sensitive and is not a production-ready release.

## Change

When a block has no transactions and its work class is Native, the validation path avoids cloning the entire growing state. It retains the previous miner account and minted total, applies the existing block reward, verifies the same account root, and rolls back if validation fails or unwinds. Blocks with transactions and other work classes use the existing path. Review all state effects, panic/overflow behavior and rollback semantics independently.

## Observations

On one Intel i7-12700F host, native-compiled original and candidate proofcheck builds used the same frozen chain, release settings and performance core. At 50,000 blocks, total verification and proof reconstruction took 181.25 s original and 77.92 s candidate. At 100,000 blocks replay took 827 s original and 188 s candidate; concurrent background work makes this an indicative rather than controlled benchmark. All reconstructed blocks matched their saved bytes.

The candidate replayed 338,509 saved blocks in 632 s and reconstructed them byte for byte. A separate pool run reached API readiness in 8 min 29 s against a roughly 62 min original service restart on the same saved chain; the service binaries and test conditions were not identical. Reported saved tip, account count, supply figures, target, total work and job counts matched. Two additional candidate restarts reached readiness in 8 min 23 s and 8 min 31 s; the node reconnected and matched the original live tip. A short GPU solo test reported 242 accepted shares, zero refused and two receipts, with no block found.

Three targeted tests, 43 library tests and 25 selected integration tests passed. These checks do not independently compare every state field or establish consensus safety. A complete original-versus-candidate full-state differential, malformed input and panic fuzzing, chain reorganisation and crash/restart tests, cross-platform reproduction and independent review remain necessary. No checkpoint or historical validation is skipped.

This is shared for discussion and independent evaluation, not as a request to deploy.
