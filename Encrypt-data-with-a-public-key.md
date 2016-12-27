For encrypt data with a public key that was generated as shown [here](https://github.com/astrapi69/mystic-crypt/wiki/Generate-public-and-private-key-with-OpenSSL) you can read it from a File with following code:

```
	final File keyPemDir = new File("pem");
	final File publickeyPemFile = new File(keyPemDir, "public.pem");	
	final PublicKey publicKey = KeyExtensions.readPemPublicKey(publickeyPemFile);
```

Now we have the public key as a java object that we can use in the crypt model:
```
	final CryptModel<Cipher, PublicKey> encryptModel = CryptModel.<Cipher, PublicKey> builder()
		.key(publicKey)
		.algorithm(KeyPairWithModeAndPaddingAlgorithm.RSA_ECB_OAEPWithSHA256AndMGF1Padding)
		.build();
```

This sets the public key and the algorithm that is needed for initialize the cipher object for encryption.

With the crypt model we can instantiate a PublicKeyEncryptor object:
```
	final PublicKeyEncryptor encryptor = new PublicKeyEncryptor(encryptModel);
```

The final step is to call the encrypt method with the data that shell be encrypted:
```
	final String test = "Lorem ipsum dolor sit amet, consetetur sadipscing elitr";
	final byte[] testBytes = test.getBytes("UTF-8");

	byte[] encrypted = encryptor.encrypt(testBytes);
```