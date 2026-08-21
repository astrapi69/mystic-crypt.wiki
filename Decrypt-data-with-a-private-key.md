For decrypt data that was encrypted with a public key([example](https://github.com/astrapi69/mystic-crypt/wiki/Encrypt-data-with-a-public-key)) you need first the pendant private key. You can read a private key from a file with following code:

```java
import java.io.File;
import java.security.PrivateKey;
import io.github.astrapi69.crypt.data.key.reader.PrivateKeyReader;

File keyPemDir = new File("pem");
File privatekeyPemFile = new File(keyPemDir, "private.pem");
PrivateKey privateKey = PrivateKeyReader.readPemPrivateKey(privatekeyPemFile);
```

We take the scenario of a signin where the password is encrypted before with the public key and is send to the server. The encrypted(encoded) byte array what we get from the client we have now to decrypt with the private key.

With the private key we can instantiate a `PrivateKeyDecryptor` directly:

```java
import io.github.astrapi69.mystic.crypt.key.PrivateKeyDecryptor;

PrivateKeyDecryptor decryptor = new PrivateKeyDecryptor(privateKey);
```

The final step is to call the decrypt method with the data that shall be decrypted:

```java
byte[] decrypted = decryptor.decrypt(encrypted);
```

For display it in a String object you can put the result in a String object and show it at the console:

```java
String decryptedString = new String(decrypted, "UTF-8");
System.out.println(decryptedString);
```

In the scenario with the password we have now to compare if they are equal and grand access or deny access if the password is not equal.

If you'd rather build the `CryptModel` yourself, `PrivateKeyDecryptor` also has a constructor that
takes a `CryptModel<Cipher, PrivateKey, byte[]>` directly - see the class javadoc for details.
