# rattle-chacha

RFC 8439 `ChaCha20`, `Poly1305` (exact 130-bit arithmetic), `ChaCha20-Poly1305`, `HChaCha20` & 192-bit nonce `XChaCha20-Poly1305` AEAD — part of the `PraxisGrove` Pure-Rattle extended standard library (`rattle-stdx`).

## Targets

- `//rattle_chacha`: Pure-Rattle library targeting `x86_64-linux`.
- `//rattle_chacha_test`: Unit test suite.
- `formal/src/Lib.antt`: Mechanized AnTT formal verification suite (checked by both `antt` fast kernel and `antt-core` Aeneas-proved kernel).

## License

Apache-2.0
