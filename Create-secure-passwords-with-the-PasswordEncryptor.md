In this section we see how to secure passwords with the PasswordEncryptor.

Why encrypting passwords?

In a secure app you have to hash the passwords of your users, so no one - not even the admin
of your app - can see them in plain text. Hash algorithms are one-way: there is no way to
decrypt a hashed password back to the original.

There are still ways to attack a hashed password (dictionary, brute-force, lookup-tables,
reverse-lookup-tables and rainbow-table attacks), but a proper password-hashing algorithm makes
this expensive and slow.

## Argon2id (recommended)

`PasswordEncryptor` hashes passwords with [Argon2id](https://en.wikipedia.org/wiki/Argon2), a
memory-hard algorithm specifically designed for password storage - unlike a general-purpose hash
function (deliberately fast, the opposite of what password hashing needs), Argon2id is
deliberately slow and memory-expensive, which makes large-scale cracking attempts costly. A fresh
random salt is generated on every call, and the salt plus all parameters travel together with the
hash in the returned string (PHC format), so verifying only ever needs the password and that one
string - no separate salt column to manage.

			import io.github.astrapi69.mystic.crypt.pw.PasswordEncryptor;
			...
			PasswordEncryptor passwordService = PasswordEncryptor.getInstance();
			String encodedHash = passwordService.hashPasswordArgon2id(password);
			// store encodedHash - it already contains the salt and Argon2id parameters

			// later, to verify a login attempt:
			boolean matches = passwordService.matchArgon2id(password, encodedHash);

## PBKDF2 (interop only)

`hashPasswordPbkdf2`/`matchPbkdf2` work the same way, for systems that specifically require
PBKDF2-HMAC-SHA256. Prefer Argon2id above for new code - PBKDF2 is not memory-hard and is
comparatively cheap to attack in parallel on GPUs/ASICs even at a high iteration count.

			String encodedHash = passwordService.hashPasswordPbkdf2(password);
			boolean matches = passwordService.matchPbkdf2(password, encodedHash);

## Other password-hashing algorithms

`BcryptHasher` and `ScryptHasher` (package `io.github.astrapi69.mystic.crypt.sha`) are also
available for interop with systems that specifically require bcrypt or scrypt. Argon2id remains
the recommended default for anything new - see
[docs/CRYPTO_CAPABILITIES.md](https://github.com/astrapi69/mystic-crypt/blob/develop/docs/CRYPTO_CAPABILITIES.md)
in the repository for the full password-hashing comparison.

## Common pitfall with salt

Never reuse the same salt across different passwords, and never hand-roll your own salt handling
if you can avoid it - `hashPasswordArgon2id`/`hashPasswordPbkdf2` already generate a fresh random
salt per call and encode it with the hash, so there is nothing left for you to manage.

## useful method for create password

* [diceware](https://www.rempe.us/diceware/#diceware)
* [dicewarefaq](http://world.std.com/~reinhold/dicewarefaq.html#calculatingentropy)
* [check your password](https://howsecureismypassword.net/)
