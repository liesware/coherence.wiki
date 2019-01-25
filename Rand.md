[spec](https://www.cryptopp.com/wiki/RandomNumberGenerator)

# How to ???

```python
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

data_js='{"version":1,"algorithm":"RAND_RP","length":12}'
sending(data_js)

```
In this example we generate 12 random bytes with RAND_RP algorithm without entropy.

* On _data_js["algorithm"]_ can be one of _{RAND_RP, RAND_AUTO, RAND_RDRAND}_

To add entropy we need to the parameter _"entropy": INT_
* 0 means with entropy using /dev/urandom
* 1 means with entropy using /dev/random
* 2 means without entropy

Json to rand

```json
{"version":1,"algorithm":"rand flavor","length":INT ,"entropy":INT}
```