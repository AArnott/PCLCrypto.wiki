PCLCrypto does not implement cryptography. It merely exposes cryptography that is in the underlying platform in a common PCL-compatible API. The API may allow calling into crypto functions or algorithms that are not available on an individual platform that you run on, in which case you may get a `NotSupportedException` at runtime.
The tables below serve as a guide so you can predict what you can expect to work:

## Symmetric encryption algorithms

| Algorithm | wp80 | wpa81 | win80 | monotouch/ios | android
| --- | --- | --- | --- | --- | --- | 
| AES
| DES
| 3DES
| RC2
| RC4

### Block modes

| Algorithm | wp80 | wpa81 | win80 | monotouch/ios | android
| --- | --- | --- | --- | --- | --- | 
| CBC
| ECB
| CCM
| GCM

### Padding

| Algorithm | wp80 | wpa81 | win80 | monotouch/ios | android
| --- | --- | --- | --- | --- | --- | 
| None
| PKCS7
| Zeros

## Asymmetric encryption algorithms

| Algorithm | wp80 | wpa81 | win80 | monotouch/ios | android
| --- | --- | --- | --- | --- | --- | 
| DSA
| ECDSA
| RSA
| RSA-OAEP
| RSASign
| RsaSignPss

### Key serialization formats

#### Private keys

| Format | wp80 | wpa81 | win80 | monotouch/ios | android
| --- | --- | --- | --- | --- | --- | 
| PKCS8 Raw Private Key info
| PKCS1 RSA
| BCrypt
| CAPI1

#### Public keys

| Format | wp80 | wpa81 | win80 | monotouch/ios | android
| --- | --- | --- | --- | --- | --- | 
| X.509 Subject Public Key Info
| PKCS1 RSA
| BCrypt
| CAPI1

## Key derivation algorithms

| Algorithm | wp80 | wpa81 | win80 | monotouch/ios | android
| --- | --- | --- | --- | --- | --- | 
| Pbkdf2
| Sp800108CtrHmac
| Sp80056aConcat

## Hash algorithms

| Algorithm | wp80 | wpa81 | win80 | monotouch/ios | android
| --- | --- | --- | --- | --- | --- | 
| MD5
| SHA-1
| SHA-256
| SHA-384
| SHA-512

## MAC algorithms

| Algorithm | wp80 | wpa81 | win80 | monotouch/ios | android
| --- | --- | --- | --- | --- | --- | 
| AES-CMAC
| HMAC-MD5
| HMAC-SHA1
| HMAC-SHA256
| HMAC-SHA384
| HMAC-SHA512

## Legend

| Symbol | Explanation
| --- | --- |
| :white_check_mark: | Supported, with functionality that exceeds that which is exposed by the platform's typical APIs
| :ballot_box_with_check: | Supported by platform and PCLCrypto
| :black_medium_small_square: | Supported by platform, but not yet by PCLCrypto
| :no_entry: | Not available on the platform. If you require this, consider [BouncyCastle-PCL][BC], which implements crypto and can fill gaps in the platform.

[BC]: https://github.com/onovotny/BouncyCastle-PCL
