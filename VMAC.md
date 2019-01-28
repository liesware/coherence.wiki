# MAC

In order to understand _hex_ and _type_ parameters read [Hash](https://github.com/liesware/coherence/wiki/Hash) 

## VMAC

[spec](http://www.fastcrypto.org/vmac/)

Description:
Message authentication code based on universal hash.

Uses: 
High performance on 64-bit machines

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

data_js='{"version":1,"algorithm":"VMAC","type":"string","plaintext":"Hello world!",\
"hex":0,"key":"0123456789ABCDEF0123456789ABCDEF", "iv":"0123456789ABCDEF0123456789ABCDEF",\
"family":"aes"}'
sending(data_js)

```
Calculate VMAC-AES to string _"Hello world!"_ with the key and iv given.

On _data_js["family"]_ can be one of _{"aes", "rc6", "mars","serpent","twofish', "cast256"}_

Json to HMAC string
```json
{"version":1,"algorithm":"VMAC","type":"string","plaintext":"your string","hex":BOOL,
"key":"Hex stringsize=32-64","iv":"Hex stringsize=32","family":"block flavor"}

```

Json to HMAC file

```json
{"version":1,"algorithm":"CMAC","type":"file","file":"your file",
"key":"Hex stringsize=32-64","iv":"Hex stringsize=32","family":"block flavor"}

```



