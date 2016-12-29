For decrypt data that was encrypted with a public key([example](https://github.com/astrapi69/mystic-crypt/wiki/Encrypt-data-with-a-public-key)) you need first the pendant private key. You can read a private key from a file with following code:
```
File keyPemDir = new File("pem");
File privatekeyPemFile = new File(keyPemDir, "private.pem");
PrivateKey privateKey = KeyExtensions.readPemPrivateKey(privatekeyPemFile);
```
We take the scenario of a signin where the password is encrypted before with the public key and is send to the server. The encrypted(encoded) byte array what we get from the client we have now to decrypt with the private key. Therefore we build a crypt model with all needed data.

```
CryptModel<Cipher, PrivateKey> decryptModel = CryptModel.<Cipher, PrivateKey> builder()
	.key(privateKey)
	.algorithm(KeyPairWithModeAndPaddingAlgorithm.RSA_ECB_OAEPWithSHA256AndMGF1Padding)
	.build();
```
This sets the private key and the algorithm that is needed for initialize the cipher object for decryption.

With the crypt model we can instantiate a PrivateKeyDecryptor object:
```
PrivateKeyDecryptor decryptor = new PrivateKeyDecryptor(decryptModel);
```

The final step is to call the decrypt method with the data that shell be decrypted:
```
byte[] decrypted = decryptor.decrypt(encrypted);
```
For display it in a String object you can put the result in a String object and show it at the console:
```
String decryptedString = new String(decrypted, "UTF-8");
System.out.println(decryptedString);
```
In the scenario with the password we have now to compare if they are equal and grand access or deny access if the password is not equal.