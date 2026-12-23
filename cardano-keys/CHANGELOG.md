# Changelog for cardano-keys

## 12.0.0.0 -- 2026-12-24

- Allow `cardano-ledger-core` 1.25 and `cardano-ledger-shelley` 1.22, for `cardano-node` 12.0.
  (compatible)
  [PR 20](https://github.com/intersectmbo/cardano-keys/pull/20)

## 11.1.0.0 -- 2026-12-19

- Build against `cardano-crypto-class` 2.7. BLS verification keys now serialise uncompressed, which changes their `bls_vk` Bech32 encoding. Proofs of possession use the IETF `BLS_POP_` domain separation tag, so proofs made by earlier versions do not verify. The BLS text envelope types are spelled `Minimal-Signature-Size` instead of `Mininimal-Signature-Size`.
  (breaking)
  [PR 18](https://github.com/intersectmbo/cardano-keys/pull/18)

- The error for a payment signing key that cannot be read now says "deserialise" instead of "serialise".
  (bugfix)
  [PR 13](https://github.com/intersectmbo/cardano-keys/pull/13)

- `renderFileError` shows the file path once instead of twice when a file cannot be read.
  (bugfix)
  [PR 12](https://github.com/intersectmbo/cardano-keys/pull/12)

## 11.0.0.0 -- 2026-09-15

- Add the key layer ported from `cardano-config` PR #13: the Cardano key types for every key role, with their raw-bytes, hex, CBOR and text-envelope serialisation.
  Bring the bech32 serialisation layer over with the types, so that `SerialiseAsBech32`, `UsingBech32` and the bech32-backed JSON instances are not orphans.
  Let a type accept several text envelope type strings, writing the first of them.
  Add the operational certificate accessors and the `checkKesKeyMatchesOpCert` consistency check, plus the credential file readers asked for in issue #2.
  (feature)
  [PR 4](https://github.com/intersectmbo/cardano-keys/pull/4)

