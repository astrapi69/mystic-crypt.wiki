This page is a quick tour of the modern cryptography mystic-crypt provides beyond classic AES/RSA
encryption. For the full, continuously-verified matrix of what's implemented (and what's
deliberately out of scope, and why) across mystic-crypt / crypt-data / crypt-api, see
[docs/CRYPTO_CAPABILITIES.md](https://github.com/astrapi69/mystic-crypt/blob/develop/docs/CRYPTO_CAPABILITIES.md)
in the repository - that document is the source of truth; this page is a shorter, less formal
pointer into it.

All classes below live in package `io.github.astrapi69.mystic.crypt.*` unless noted otherwise.

## Signatures and key agreement (JDK-native, no Bouncy Castle)

* **Ed25519** signatures - `key.Ed25519Signer` / `key.Ed25519Verifier`. Native since JDK 15.
* **X25519** key agreement - `key.X25519KeyExchange`. Native since JDK 11. Derives the raw ECDH
  shared secret and runs it through HKDF rather than using it directly.

## Post-quantum cryptography (NIST FIPS 203/204/205, Bouncy Castle-backed)

* **ML-KEM** (Kyber, key encapsulation) - `key.MlKemKeyExchange`.
* **ML-DSA** (Dilithium, signatures) - `key.MlDsaSigner` / `key.MlDsaVerifier`.
* **SLH-DSA** (SPHINCS+, hash-based signatures) - `key.SlhDsaSigner` / `key.SlhDsaVerifier` - a
  conservative fallback if ML-DSA's lattice-based assumption is ever broken.
* **Hybrid X25519+ML-KEM** - `key.HybridKemKeyExchange`, the NIST-recommended transitional
  combiner: security holds as long as *either* the classical or the post-quantum half stays
  unbroken.

## Password hashing

* **Argon2id** (recommended default) - `PasswordEncryptor.hashPasswordArgon2id(String)` /
  `.matchArgon2id(String, String)`, see
  [Create secure passwords with the PasswordEncryptor](https://github.com/astrapi69/mystic-crypt/wiki/Create-secure-passwords-with-the-PasswordEncryptor).
* **PBKDF2**, **bcrypt**, **scrypt** - available for interop with systems that specifically
  require one of them.

## Symmetric encryption and hashing

* **ChaCha20-Poly1305** - `MysticSymmetricAlgorithm.CHACHA20_POLY1305`, wired into the same
  encryptor/decryptor classes as AES-GCM. JDK-native (SunJCE).
* **BLAKE2b / BLAKE2s** hashing - `sha.Blake2bHasher` / `sha.Blake2sHasher`, including keyed
  (MAC) mode.
* **Key-committing AEAD** - `aead.KeyCommittingAeadEncryptor`, closes the "invisible salamanders"
  gap for multi-recipient/abuse-reporting use cases where a single ciphertext might later be
  re-decrypted under a different key than originally used.

## Secret sharing and key agreement protocols

* **Shamir's Secret Sharing** - `crypt-data`'s `factory.ShamirSecretSharingFactory`.
* **Feldman Verifiable Secret Sharing** - `secret.FeldmanVSS`, adds public commitments so shares
  can be verified before reconstruction.
* **J-PAKE** (password-authenticated key exchange) - `key.JpakeKeyExchange`.
* **AES Key Wrap** (RFC 3394) - `crypt-data`'s `factory.KeyWrapFactory`.
* **HSM / PKCS#11** - `crypt-data`'s `factory.Pkcs11Factory`, configures the JDK's built-in
  `SunPKCS11` provider so key material never leaves the token.

## In progress (not yet on `develop`)

bcrypt/scrypt (`sha.BcryptHasher` / `sha.ScryptHasher`) and SRP-6a
(`srp.SRP6aClient` / `srp.SRP6aServer` / `srp.SRP6aVerifierGenerator`) currently live on branch
`check-missing-implementations-c896e`, pending merge.
