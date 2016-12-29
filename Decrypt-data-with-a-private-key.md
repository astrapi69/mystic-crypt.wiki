For decrypt data that was encrypted with a public key([example](https://github.com/astrapi69/mystic-crypt/wiki/Encrypt-data-with-a-public-key)) you need first the pendant private key. You can read a private key from a file with following code:
```
final File keyPemDir = new File("pem");
final File privatekeyPemFile = new File(keyPemDir, "private.pem");
final PrivateKey privateKey = KeyExtensions.readPemPrivateKey(privatekeyPemFile);
```
We take the scenario of a signin where the password is encrypted before with the public key and is send to the server. The encrypted(encoded) byte array what we get from the client we have now to decrypt with the private key. Therefore we build a crypt model with all needed data.