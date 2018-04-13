## Basic Rules
When you send a json to Coherence, it only accepts (something like base64):
> alphanum + "!\"#$%&\'()*+,-./:;<=>?@[\\]^_`{|}~  "

```
#!/usr/bin/env python

import socket
import json
import os,binascii

def sending(message):
	ip = '127.0.0.1'
	port = 6613
	BUFFER_SIZE = 65536
	s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
	s.connect((ip, port))
	s.send(message)
	data = s.recv(BUFFER_SIZE)
	s.close()
	return data

data_js='{"version":1,"algorithm":"SHA3_512","type":"string","plaintext":"616263","hex":1}'
sending(data_js)
```
Substitute data_js with your own json


## Hash
Apply hash sha3_512 to hex string "616263"
> {"version":1,"algorithm":"SHA3_512","type":"string","plaintext":"616263","hex":1}

Apply hash sha3_512 to string "mayhem"
> {"version":1,"algorithm":"SHA3_512","type":"string","plaintext":"mayhem","hex":0}

Apply hash sha3_512 to string "mayhem"
> {"version":1,"algorithm":"SHA3_512","type":"string","plaintext":"mayhem"}

Apply hash sha3_512 to file "mayhem.txt"
> {"version":1,"algorithm":"SHA3_512","type":"file","file":"mayhem.txt"}

* algorithm: (SHA3_512, SHA3_384, SHA3_256, SHA3_224, SHA_512, SHA_384, SHA_256, SHA_224, SHA_1 ,WHIRLPOOL , BLAKE2B)
* plaintext hex strings , first are decode and then applies algorithm

## Rand numbers
Generate  12 bytes with RAND_RP without entropy
> {"version":1,"algorithm":"RAND_RP","length":12}

Generate  12 bytes with RAND_RP with entropy using /dev/urandom 
> {"version":1,"algorithm":"RAND_RP","length":12,"entropy":0}

Generate  12 bytes with RAND_RP with entropy using /dev/random 
> {"version":1,"algorithm":"RAND_RP","length":12,"entropy":1}

Generate  12 bytes with RAND_RP without entropy
> {"version":1,"algorithm":"RAND_RP","length":12,"entropy":2}

* algorithm: (RAND_RP, RAND_AUTO, RAND_RDRAND)
* Note: RAND_RDRAND does not need entropy

## Argon2

Generate hash password with argon2i from hex string "0123456789ABCDEF" with t_cost, m_cost, parallelism and salt parameters given.
> {"algorithm": "ARGON2", "family": "argon2i", "plaintext": "0123456789ABCDEF", "hashlen": 32, "hex": 1, "t_cost": 10, "version": 1, "parallelism": 4, "m_cost": 16, "salt": "ABABABABABABABABABABABABABABABAB", "operation": "hash"}

Generate hash password with argon2i from string "mayhem" with t_cost, m_cost, parallelism and salt parameters given.
> {"algorithm": "ARGON2", "family": "argon2i", "plaintext": "mayhem", "hashlen": 32, "hex": 0, "t_cost": 10, "version": 1, "parallelism": 4, "m_cost": 16, "salt": "ABABABABABABABABABABABABABABABAB", "operation": "hash"}


Generate hash password with argon2i from string "mayhem" with t_cost, m_cost, parallelism and salt parameters given.
> {"algorithm": "ARGON2", "family": "argon2i", "plaintext": "mayhem", "hashlen": 32, "t_cost": 10, "version": 1, "parallelism": 4, "m_cost": 16, "salt": "ABABABABABABABABABABABABABABABAB", "operation": "hash"}

* https://github.com/P-H-C/phc-winner-argon2
* family: (argon2i, argon2d, argon2id)
* plaintext hex strings , first are decode and then applies algorithm
* Note 1: salt is a hex string

Verify the hex password "0123456789ABCDEF" with argon2i from pwd given.
> {"algorithm": "ARGON2V", "family": "argon2i", "plaintext": "0123456789ABCDEF", "hex": 1, "pwd": "246172676F6E326924763D3139246D3D36353533362C743D31302C703D342451554A42516B464351554A42516B464351554A42516B464351554A42516B464351554A42516B464351554924363276556D62556E2B446D5253385539662F4855656545485262672B4844755631674B4C723956357A3730", "version": 1, "operation": "verify"}

Verify the password "0123456789ABCDEF" with argon2i from pwd given.
> {"algorithm": "ARGON2V", "family": "argon2i", "plaintext": "0123456789ABCDEF", "hex": 0, "pwd": "246172676F6E326924763D3139246D3D36353533362C743D31302C703D342451554A42516B464351554A42516B464351554A42516B464351554A42516B464351554A42516B464351554924363276556D62556E2B446D5253385539662F4855656545485262672B4844755631674B4C723956357A3730", "version": 1, "operation": "verify"}

Verify the password "0123456789ABCDEF" with argon2i from pwd given.
> {"algorithm": "ARGON2V", "family": "argon2i", "plaintext": "0123456789ABCDEF", "pwd": "246172676F6E326924763D3139246D3D36353533362C743D31302C703D342451554A42516B464351554A42516B464351554A42516B464351554A42516B464351554A42516B464351554924363276556D62556E2B446D5253385539662F4855656545485262672B4844755631674B4C723956357A3730", "version": 1, "operation": "verify"}

* family: (argon2i, argon2d, argon2id)
* Note 1: plaintext hex strings , first are decode and then applies algorithm

## POLY1305

Calculate POLY1305 to hex string "616263" with the key and nonce given.
> {"version":1,"algorithm":"POLY1305","type":"string","plaintext":"616263","hex":1,"key":"0123456789ABCDEF0123456789ABCDEF0123456789ABCDEF0123456789ABCDEF","nonce":"0123456789ABCDEF0123456789ABCDEF"}

Calculate POLY1305 to string "abc" with the key and nonce given.
 > {"version":1,"algorithm":"POLY1305","type":"string","plaintext":"abc","hex":0,"key":"0123456789ABCDEF0123456789ABCDEF0123456789ABCDEF0123456789ABCDEF","nonce":"0123456789ABCDEF0123456789ABCDEF"}

Calculate POLY1305 to string "abc" with the key and nonce given.
> {"version":1,"algorithm":"POLY1305","type":"string","plaintext":"abc","key":"0123456789ABCDEF0123456789ABCDEF0123456789ABCDEF0123456789ABCDEF","nonce":"0123456789ABCDEF0123456789ABCDEF"}

Calculate POLY1305 to file "file_test/AB.mayhem" with the key and nonce given.
> {"version":1,"algorithm":"POLY1305","type":"file","file":"file_test/AB.mayhem","key":"0123456789ABCDEF0123456789ABCDEF0123456789ABCDEF0123456789ABCDEF","nonce":"0123456789ABCDEF0123456789ABCDEF"}

* Note 1: plaintext hex strings , first are decode and then applies algorithm
* Note 2: key, nonce are hex strings


## HMAC
Calculate HMAC-SHA3_512 to hex string "616263"  with the key given.
> {"version":1,"algorithm":"HMAC","type":"string","plaintext":"616263","hex":1,"key":"0123456789ABCDEF0123456789ABCDEF0123456789ABCDEF0123456789ABCDEF","family":"sha3_512"}

Calculate HMAC-SHA3_512 to string "abc"  with the key given
> {"version":1,"algorithm":"HMAC","type":"string","plaintext":"abc","hex":0,"key":"0123456789ABCDEF0123456789ABCDEF0123456789ABCDEF0123456789ABCDEF","family":"sha3_512"}

Calculate HMAC-SHA3_512 to string "abc"  with the key given
> {"version":1,"algorithm":"HMAC","type":"string","plaintext":"abc","key":"0123456789ABCDEF0123456789ABCDEF0123456789ABCDEF0123456789ABCDEF","family":"sha3_512"}

Calculate HMAC-SHA3_512 to file "file_test/AB.mayhem"  with the key given
> {"version":1,"algorithm":"HMAC","type":"file","file":"file_test/AB.mayhem","key":"0123456789ABCDEF0123456789ABCDEF0123456789ABCDEF0123456789ABCDEF","family":"sha3_512"}

* family:  (SHA3_512, SHA3_384, SHA3_256, SHA3_224, SHA_512, SHA_384, SHA_256, SHA_224, SHA_1 ,WHIRLPOOL)
* Note 1: plaintext hex strings , first are decode and then applies algorithm
* Note 2: key is hex string

## CMAC
Calculate CMAC-AES to hex string "616263" with the key given
> {"version":1,"algorithm":"CMAC","type":"string","plaintext":"616263","hex":1,"key":"0123456789ABCDEF0123456789ABCDEF0123456789ABCDEF0123456789ABCDEF" ,"family":"aes"}

Calculate CMAC-AES to string "abc" with the key given
> {"version":1,"algorithm":"CMAC","type":"string","plaintext":"abc","hex":0,"key":"0123456789ABCDEF0123456789ABCDEF0123456789ABCDEF0123456789ABCDEF","family":"aes"}

Calculate CMAC-AES to string "abc" with the key given
> {"version":1,"algorithm":"CMAC","type":"string","plaintext":"abc","key":"0123456789ABCDEF0123456789ABCDEF0123456789ABCDEF0123456789ABCDEF","family":"aes"}

Calculate CMAC-AES to file "file_test/AB.mayhem" with the key given
 > {"version":1,"algorithm":"CMAC","type":"file","file":"file_test/AB.mayhem","key":"0123456789ABCDEF0123456789ABCDEF0123456789ABCDEF0123456789ABCDEF","family":"aes"}

* family: ("aes", "rc6", "mars","serpent","twofish', "cast256")
* Note 1: plaintext hex strings , first are decode and then applies algorithm
* Note 2: key is hex string

## VMAC

Calculate CMAC-AES to hex string "616263" with the key and iv given
> {"version":1,"algorithm":"VMAC","type":"string","plaintext":"616263","hex":1,"key":"0123456789ABCDEF0123456789ABCDEF0123456789ABCDEF0123456789ABCDEF","iv":"0123456789ABCDEF0123456789ABCDEF","family":"aes"}

Calculate CMAC-AES to  string "abc" with the key and iv given
> {"version":1,"algorithm":"VMAC","type":"string","plaintext":"abc","hex":0,"key":"0123456789ABCDEF0123456789ABCDEF0123456789ABCDEF0123456789ABCDEF","iv":"0123456789ABCDEF0123456789ABCDEF","family":"aes"}

Calculate CMAC-AES to  string "abc" with the key and iv given
> {"version":1,"algorithm":"VMAC","type":"string","plaintext":"abc","key":"0123456789ABCDEF0123456789ABCDEF0123456789ABCDEF0123456789ABCDEF","iv":"0123456789ABCDEF0123456789ABCDEF","family":"aes"}

Calculate CMAC-AES to file "file_test/AB.mayhem" with the key and iv given
> {"version":1,"algorithm":"VMAC","type":"file","file":"file_test/AB.mayhem","key":"0123456789ABCDEF0123456789ABCDEF0123456789ABCDEF0123456789ABCDEF","iv":"0123456789ABCDEF0123456789ABCDEF","family":"aes"}

* family: ("aes", "rc6", "mars","serpent","twofish', "cast256")
* Note 1: plaintext hex strings , first are decode and then applies algorithm
* Note 2: key,iv are hex strings

## Stream

Encrypt with sosemanuk the hex string "616263" with the key and iv given.
> {"algorithm":"SOSEMANUK","plaintext":"616263","hex":1,"iv":"b05691ef92cb9c9bf77e5613819fc4ea","version":1,"key":"7f685ba92789f0d8d421038f2b1b4fcd73be586d81795ec3ab7939975b7b896e","operation":"enc","type":"string"}

Decrypt with sosemanuk the hex string "2F99C7" with the key and iv given.
> {"algorithm":"SOSEMANUK","plaintext":"2F99C7","hex":1,"iv":"b05691ef92cb9c9bf77e5613819fc4ea","version":1,"key":"7f685ba92789f0d8d421038f2b1b4fcd73be586d81795ec3ab7939975b7b896e","operation":"dec","type":"string"}

Encrypt with sosemanuk the string "Hello world" with the key and iv given.
> {"algorithm": "SOSEMANUK", "plaintext": "Hello world", "hex": 0, "iv": "fdd48f4c3e7b38d8340d843af4ee4105", "version": 1, "key":"5845b90c901e1e23155fee366aad083c843d86d3bbff5203821bdc1fc44870b6", "operation": "enc", "type": "string"}

Decrypt with sosemanuk the hex string "0B38620DDAE1B83B036DC9" with the key and iv given.
> {"algorithm": "SOSEMANUK", "plaintext": "0B38620DDAE1B83B036DC9", "hex": 0, "iv": "fdd48f4c3e7b38d8340d843af4ee4105", "version": 1, "key":"5845b90c901e1e23155fee366aad083c843d86d3bbff5203821bdc1fc44870b6", "operation": "dec", "type": "string"}

Encrypt with sosemanuk the string "Hello world" with the key and iv given.
> {"algorithm": "SOSEMANUK", "plaintext": "Hello world", "iv": "cf29562a250732c6c126d28e903f1ab2", "version": 1, "key": "bcd3db7c5c17bfa7d937748f97dd11e7f84247c6c62c27afeca2ee9c19d79703", "operation": "enc", "type": "string"}

Decrypt with sosemanuk the hex string "0B38620DDAE1B83B036DC9" with the key and iv given.
> {"algorithm": "SOSEMANUK", "plaintext": "A27EA0F6A1CA0649938D38", "iv": "cf29562a250732c6c126d28e903f1ab2", "version": 1, "key": "bcd3db7c5c17bfa7d937748f97dd11e7f84247c6c62c27afeca2ee9c19d79703", "operation": "dec", "type": "string"}

Encrypt with sosemanuk the file "file_test/AB.mayhem" with the key and iv given.
> {"file": "file_test/AB.mayhem", "algorithm": "SOSEMANUK", "iv": "b7b6c3b588d06bc8f3d0eb48918dfd36", "version": 1,"key": "3ff44eca6261be2276ff25a54039eac8418f26750233018c2692f9c98e4ef53b", "operation": "enc", "type": "file"}

Decrypt with sosemanuk the file "file_test/AB.mayhem.enc" with the key and iv given.
> {"file": "file_test/AB.mayhem.enc", "algorithm": "SOSEMANUK", "iv": "b7b6c3b588d06bc8f3d0eb48918dfd36", "version": 1, "key": "3ff44eca6261be2276ff25a54039eac8418f26750233018c2692f9c98e4ef53b", "operation": "dec", "type": "file"}


* algorithm: ("SOSEMANUK", "SALSA20")
* Note 1: plaintext hex strings , first are decode and then applies algorithm
* Note 2: key,iv are hex strings
* Note 3: For string decryption the plaintext is hex
* Note 4: For file encryption output is the name file + ".enc"
* Note 5: For file decryption output is the name file + ".dec"
* Note 6: Salsa20 uses 8 bit iv

## Block


