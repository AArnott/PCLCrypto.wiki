Cryptographic keys must be of a particular length, which varies based on the cryptographic algorithm used and sometimes the underlying implementation. You may find [this MSDN article][1]'s sample .NET Framework console application useful in determining valid key sizes.

Note that keys should *not* simply be a user password. [Use a key derivation algorithm][2] to transform a user password to a cryptographic key of fixed length.

 [1]: https://msdn.microsoft.com/en-us/library/system.security.cryptography.symmetricalgorithm.legalkeysizes(v=vs.110).aspx
 [2]: Crypto-Recipes#derive-a-symmetric-key-from-a-password