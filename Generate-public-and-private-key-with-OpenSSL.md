Here is a small description how to generate the public and private key with OpenSSL.

```shell
:~$ openssl genrsa -out keypair.pem 2048
Generating RSA private key, 2048 bit long modulus
.................................................
.................................................
....................+++
e is 65537 (0x10001)
```
The above command creates the 'keypair.pem' file in the current directory.


To convert it into the required (PKCS#8, DER) format:
```shell
:~$ openssl pkcs8 -topk8 -in keypair.pem -outform DER -out private.der -nocrypt
writing RSA key
```
This creates the file 'private.der' what represents the private key.


The next step is to generate the pendant public key from the private key:
```shell
:~$ openssl rsa -in keypair.pem -outform DER -pubout -out public.der
```
This creates the file 'public.der' what represents the public key.

The generated files are used in the project mystic-core in the unit tests.

# Generate the pem files

```shell
:~$ openssl rsa -pubout -in keypair.pem -out public.pem
```


```shell
:~$ 
```