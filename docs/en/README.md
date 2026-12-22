<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# crypto

**Hashes, encryption, signatures, key agreement and password storage**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

Standard cryptographic algorithms written in SultanC, with no external library. Signing, key agreement and authenticated encryption are written so that their running time does not depend on the secret key.

## Features

- Hashes: SHA-256, SHA-384, SHA-512 and BLAKE2b
- Authenticated encryption: AES-GCM and ChaCha20-Poly1305
- Signatures: Ed25519, ECDSA on P-256 and P-384, and RSA
- Key agreement: X25519, and ECDH on P-256 and P-384
- Password storage: Argon2id, scrypt and bcrypt
- Message authentication and key derivation: HMAC, HKDF and PBKDF2

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add crypto
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `crypto.sha256` | `تشفير.شا256` | SHA-256 |
| `crypto.sha512` | `تشفير.شا512` | SHA-512 and SHA-384 |
| `crypto.blake2b` | `تشفير.بليك2ب` | BLAKE2b, with or without a key |
| `crypto.digest` | `تشفير.ملخص` | Choosing a hash at run time; HMAC, HKDF and PBKDF2 |
| `crypto.aes_gcm` | `تشفير.أيس_جي_سي_إم` | AES-GCM |
| `crypto.chacha20_poly1305` | `تشفير.تشاتشا20_بولي1305` | ChaCha20-Poly1305 |
| `crypto.ed25519` | `تشفير.إد25519` | Ed25519 signatures |
| `crypto.ecdsa` | `تشفير.إي_سي_دي_إس_إيه` | ECDSA and ECDH |
| `crypto.rsa` | `تشفير.آر_إس_إيه` | RSA verification, and PSS signing |
| `crypto.x25519` | `تشفير.إكس25519` | X25519 key agreement |
| `crypto.password` | `تشفير.كلمات_مرور` | Argon2, scrypt and bcrypt |
| `crypto.aes` | `تشفير.أيس` | The AES block cipher |
| `crypto.sha1` | `تشفير.شا1` | SHA-1, for old formats only |
| `crypto.des` | `تشفير.دي_إي_إس` | Triple DES decryption, for old formats only |
| `crypto.rc2` | `تشفير.آر_سي2` | RC2 decryption, for old formats only |
| `crypto.bignum` | `تشفير.أعداد_كبيرة` | Fixed-width arithmetic for RSA and elliptic curves |
| `crypto.field25519` | `تشفير.حقل25519` | Field arithmetic for Ed25519 and X25519 |
| `crypto.words` | `تشفير.كلمات` | 32-bit word helpers |
| `crypto.words64` | `تشفير.كلمات64` | 64-bit word helpers |

## Notes

- This package has not been independently audited.
- Never encrypt two messages with the same key and nonce.
- SHA-1, Triple DES and RC2 are broken or obsolete, and exist only for reading old key files.
- Random keys and salts come from the standard library's `std.random.system`.

## Dependencies

Installed automatically: [bigint](https://github.com/supax0/bigint), [data_encoding](https://github.com/supax0/data_encoding)

## License

[MIT](../../LICENSE)
