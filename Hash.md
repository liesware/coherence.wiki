# Hash

[HASH  Functions class](https://www.youtube.com/watch?v=tLkHk__-M6Q&index=20&list=PL6N5qY2nvvJE8X75VkXglSrVhLv1tVcfy)

## SHA3
[spec](https://csrc.nist.gov/projects/hash-functions/sha-3-project)

Descriptopn:
It is the latest member of the Secure Hash Algorithm family of standards, released by NIST.

Outputs:
512, 384, 256, 224.

Uses:
General propuse, 3GPP TS 35.231, FIPS 202 , SP 800-185. TUAK, NIST, FIPS.


## SHA2 & SHA1
[spec](https://csrc.nist.gov/publications/detail/fips/180/4/final)

[SHA1 - class](https://www.youtube.com/watch?v=JIhZWgJA-9o&index=21&list=PL6N5qY2nvvJE8X75VkXglSrVhLv1tVcfy)

Description:
NSA cryptographic hash functions.

Outputs:
SHA2: 512, 384, 256, 224.
SHA1: 160

Uses:
General propuse, backward compatibility. NIST, FIPS.

## Whirlpool
[spec](https://en.wikipedia.org/wiki/Whirlpool_(cryptography))

Description:
Hash based on AES.

Outputs:
512

Uses:
Performance is not impportant, ISO/IEC 10118-3,  NESSIE, ISO ,IEC.

## Blake2b
[spec](https://blake2.net/)

Description:
Faster hash than SHA-3, SHA2, SHA1, MD5  and at least as secure as the latest standard SHA-3.

Outputs:
512

Uses:
Performance is impportant, RFC 7693,  

# How to ???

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
        print data
	s.close()
	return data

data_js='{"version":1,"algorithm":"SHA3_512","type":"string","plaintext":"Hello world!"}'
sending(data_js)
```