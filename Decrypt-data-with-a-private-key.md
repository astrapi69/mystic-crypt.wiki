For decrypt data that was encrypted with a public key([example](https://github.com/astrapi69/mystic-crypt/wiki/Encrypt-data-with-a-public-key)) you need first the pendant private key. You can read a private key from a file with following code:
```
final File keyPemDir = new File("pem");
final File privatekeyPemFile = new File(keyPemDir, "private.pem");
final PrivateKey privateKey = KeyExtensions.readPemPrivateKey(privatekeyPemFile);
```