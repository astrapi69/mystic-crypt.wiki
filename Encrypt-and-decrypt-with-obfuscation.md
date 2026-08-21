In this section we describe how to encrypt a message with the classes and interfaces that mystic-crypt library provides.

There are many forms of encrypting a message, one of them is to obfuscate it: substituting each
character for another one, character by character, using a mapping you control. This is not
cryptographically strong (it's a classic substitution cipher, entirely fine to break by frequency
analysis) - use it for lightweight obfuscation, not for protecting real secrets. For that, see
[Create secure passwords with the PasswordEncryptor](https://github.com/astrapi69/mystic-crypt/wiki/Create-secure-passwords-with-the-PasswordEncryptor)
or the AES-GCM/ChaCha20-Poly1305 encryptors instead.

To obfuscate, we need a rule map that says which character replaces which:

```java
import com.google.common.collect.BiMap;
import com.google.common.collect.HashBiMap;
import io.github.astrapi69.mystic.crypt.obfuscation.simple.SimpleObfuscatorExtensions;

BiMap<Character, Character> rules = HashBiMap.create();
rules.put('a', 'x');
rules.put('b', 'y');
rules.put('c', 'z');

String toObfuscate = "abc";
String obfuscated = SimpleObfuscatorExtensions.obfuscateBiMap(rules, toObfuscate);
// obfuscated == "xyz"

String original = SimpleObfuscatorExtensions.disentangleBiMap(rules, obfuscated);
// original == "abc"
```

Any character you don't define in the rule map stays unchanged, so an empty map leaves the given
text as-is.

For a stateful, reusable obfuscator object instead of the static utility above, see
`SimpleCharacterObfuscator` in the same package - it wraps a
`BiMap<Character, ObfuscationRule<Character, Character>>` (each rule pairs a replacement character
with an operation) and exposes `obfuscate()`/`disentangle()` instance methods.
