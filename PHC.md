# PHC
[spec](https://password-hashing.net/)

In order to understand _hex_ and _type_ parameters read [HASH](https://github.com/liesware/coherence/wiki/Hash) 

## Argon2
[spec](https://github.com/P-H-C/phc-winner-argon2)

Description:
Password hashing winner of  PHC.

Outputs:
Variable

Uses:
Highest resistance against GPU cracking attacks,  safest against side-channel attacks.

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
	s.close()
	return data

def argon(data_js):
	req=json.loads(data_js)
	print "Hash passwd \n " + json.dumps(req) +"\n"
	data_js_n=sending(json.dumps(req))
	answ=json.loads(data_js_n)
	print "Recived Argon2 hash: \n" + (json.dumps(answ)) +"\n\n\n"
	verify= '{ "version": 1 , "algorithm":"ARGON2" ,"family":"argon2i","plaintext": "Hello world!","hex":0,"pwd":"", "operation":"verify"}';
	req=json.loads(verify)
	req["pwd"]=answ["hash"]
	print "Verify passwd \n " + json.dumps(req) +"\n"
	data_js_n=sending(json.dumps(req))
	answ_1=json.loads(data_js_n)
	print "Recived Argon verification: \n" + (json.dumps(answ_1)) +"\n\n\n"


argon2_js='{ "version": 1 , "algorithm":"ARGON2" ,"family":"argon2i","plaintext": "Hello world!","t_cost":10,"m_cost":16,"parallelism":4,\
"salt":"ABABABABABABABABABABABABABABABAB","hashlen":32, "hex":0, "operation":"hash"}'

argon(argon2_js)

```

In this example We generate hash and validate password with argon2i from string _Hello world!_ with t_cost, m_cost, parallelism and salt parameters given.

In order to understand t_cost, m_cost, parallelism and salt parameters, please read [spec](https://github.com/P-H-C/phc-winner-argon2).

* On _argon2_js["family"]_ can be one of _{argon2i, argon2d, argon2id}_
* On _argon2_js["operation"]_ can be _{hash, verify}_
* ARGON2 only supports _"type":"string"_

Json to hash

```json
{ "version": 1 , "algorithm":"ARGON2" ,"family":"argon2 flavor",
"plaintext": "your password","t_cost":INT,"m_cost":INT,"parallelism":INT,
"salt":"hex string","hashlen":INT, "hex": BOOL, "operation":"hash"}

```
Json to verify

```json
{ "version": 1 , "algorithm":"ARGON2" ,"family":"argon2 flavor",
"plaintext": "your password","hex":BOOL,"pwd":"Hex (hash arong2 string) ", 
"operation":"verify"}

```

In this tutorial We are protecting user's credentials with TLS and Argon2. It means the information is protected in motion, at rest, in use. 
[End to end user credentials protection](https://scotch.io/@liesware/end-to-end-user-credentials-protection)
