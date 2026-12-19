# NyaTerm fork notes

## Upstream synchronization (2026-12-20, picky-rs)

Rebased the nyaterm patches onto Devolutions/picky-rs@ea90aac79c65989804212a919e958e9b30a95439.
The previous tip 1977c9f86465e63966b69e4e6368064a33d32c8f is preserved at backup/nyaterm-20261220-1977c9f8.

Picky 7.0.1 includes the stable RSA and PKCS1 dependencies. Retain the
legacy key import policy with the wide-prime constructor and zeroizing
temporary copies. The optional RustCrypto provider now follows upstream.

Linux x86_64, Rust 1.99.1. All-feature picky library tests passed (356
passed, 10 ignored), including legacy RSA fixtures. Package formatting
and all-feature library Clippy passed with upstream warnings.

## Upstream baseline (2026-11-14)

- Upstream: https://github.com/Devolutions/picky-rs, master.
- Base revision: `59cf3355144b35c377761c23a70290ebe7abfca1`.
- Fork: https://github.com/nyakang/picky-rs, branch `nyaterm`.

## Stable RSA compatibility

Use RSA 0.10 and PKCS1 0.8 so SSPI and current russh/ssh-key can share one
compatible crypto graph. Retain upstream RSA blinding, fixed-width operations,
PKCS1 implicit rejection and OAEP handling; do not downgrade SSH dependencies.
Adapt key type names and typed odd primes. Zeroize temporary secret prime copies.
All imported keys use the same modulus-width prime policy to preserve legacy
unbalanced keys without choosing a width from secret factors or retrying failures.

The optional `picky-crypto-rustcrypto` provider declines RSA decryption, as its
strict RFC 8017 error contract conflicts with RSA 0.10's hardened depadding.
Encryption, signatures and public-key export remain available. This provider is
not linked by NyaTerm; Picky's authenticated JWE and SSPI paths keep direct RSA
decryption. No human-owned intent or contract files are changed.

Consume `picky`, `picky-asn1`, `picky-asn1-der` and `picky-asn1-x509` from this
same revision to avoid duplicate incompatible ASN.1 types.

## Validation

Windows x64, Rust 1.99.1:

- `cargo test -p picky --lib --all-features`: 300 passed, ten ignored.
- `cargo test -p picky-crypto-rustcrypto --features all`: 14 passed.
- `cargo test -p picky-crypto-conformance --features rustcrypto --release`: all 38 suites passed with the pinned Wycheproof submodule.
- Package clippy passed (upstream style warnings remain).
- SSPI consumer: 499 SSPI and 14 winscard library tests passed.
- Combined NyaTerm workspace check passed against local fork sources.

Real SSH/RDP endpoints and macOS/Linux execution were not exercised.
