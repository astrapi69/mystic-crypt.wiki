For encrypt data with a public key that was generated as shown [here](https://github.com/astrapi69/mystic-crypt/wiki/Generate-public-and-private-key) you can continue and read the generated file with following code:

```java
import java.io.File;
import java.security.PublicKey;
import io.github.astrapi69.crypt.data.key.reader.PublicKeyReader;

final File keyPemDir = new File("pem");
final File publickeyPemFile = new File(keyPemDir, "public.pem");
final PublicKey publicKey = PublicKeyReader.readPemPublicKey(publickeyPemFile);
```

A scenario with the public key is a sign in where the server sends the public key from the username and sends the public key as second step to encode the password from the user so the response will be encoded and not readable to any attacker. An example to do this with javascript is shown [here](http://www.jcryption.org/#examples). A full description of the sign in scenario with server to client and back is [here](https://github.com/astrapi69/mystic-crypt/wiki/Scenario-sign-in-with-public-key)

Another javascript library that supports encrypting and decrypting with public and private keys is [here](https://github.com/travist/jsencrypt)

Now we have the public key as a java object, so we can instantiate a `PublicKeyEncryptor` directly:

```java
import io.github.astrapi69.mystic.crypt.key.PublicKeyEncryptor;

final PublicKeyEncryptor encryptor = new PublicKeyEncryptor(publicKey);
```

`PublicKeyEncryptor` is a hybrid RSA+AES-GCM envelope: it generates a fresh random AES-256 key,
encrypts your actual data with that key under AES/GCM, and only uses the RSA public key to wrap
the (small, fixed-size) AES key - RSA is deliberately never used to encrypt the bulk data itself,
since RSA is unsuited to that.

The final step is to call the encrypt method with the data that shall be encrypted:

```java
final String test = "Lorem ipsum dolor sit amet, consetetur sadipscing elitr";
final byte[] testBytes = test.getBytes("UTF-8");

byte[] encrypted = encryptor.encrypt(testBytes);
```

In the scenario with the signin you can now send the encrypted data to the server where the server have the private key and can decrypted.

How to decrypt the data with the private key you can find out [here](https://github.com/astrapi69/mystic-crypt/wiki/Decrypt-data-with-a-private-key)

If you'd rather build the `CryptModel` yourself (e.g. to pick a different RSA padding scheme via
`KeyPairWithModeAndPaddingAlgorithm`), `PublicKeyEncryptor` also has a constructor that takes a
`CryptModel<Cipher, PublicKey, byte[]>` directly - see the class javadoc for details.
