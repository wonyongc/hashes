# hashes

Timestamp commitments. Each `.ots` file is an OpenTimestamps proof anchoring
the SHA-256 digest of a document (listed in `MANIFEST.txt`) into the Bitcoin
blockchain at the stated date. The source documents are published separately;
binding is by digest.

To verify once the sources are public: `ots verify -f <document> <document>.ots`,
or use the verifier at opentimestamps.org. Proofs may be upgraded in place
(`ots upgrade *.ots`) once chain attestations complete; upgrading completes the
proof and does not change the commitment time.
