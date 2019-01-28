# MAC

[HMAC video](https://www.youtube.com/watch?v=DiLPn_ldAAQ&index=22&list=PL6N5qY2nvvJE8X75VkXglSrVhLv1tVcfy)

In order to understand _hex_ and _type_ parameters read [Hash](https://github.com/liesware/coherence/wiki/Hash) 

## HMAC

[spec](https://tools.ietf.org/html/rfc2104)

Description:
Message authentication code based on hash.

Uses:
General porpuse

# How to ???

```python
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

data_js='{"version":1,"algorithm":"HMAC","type":"string","plaintext":"Hello world!","hex":0,\
"key":"0123456789ABCDEF0123456789ABCDEF","family":"sha3_512"}'
sending(data_js)
```
Calculate HMAC-SHA3_512 to string _"Hello world!"_ with the key given.

On _data_js["family"]_ can be one of _{sha3_512, sha3_384, sha3_256, sha3_224, sha_512, sha_384, sha_256, sha_224, sha_1 ,whirlpool}_

Json to HMAC string
```json
{"version":1,"algorithm":"HMAC","type":"string","plaintext":"your string","hex":BOOL,
"key":"hex string","family":"hash flavor"}

```

Json to HMAC file

```json
{"version":1,"algorithm":"HMAC","type":"file","file":"your file","
"key":"hex string","family":"hash flavor"}

```



