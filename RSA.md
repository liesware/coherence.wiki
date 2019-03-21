[RSA intro video](https://www.youtube.com/watch?v=fq6SXByItUI&index=11&list=PL6N5qY2nvvJE8X75VkXglSrVhLv1tVcfy)

[RSA video](https://www.youtube.com/watch?v=QSlWzKNbKrU&list=PL6N5qY2nvvJE8X75VkXglSrVhLv1tVcfy&index=12)

[RSA sign](https://www.youtube.com/watch?v=jbBe4AS5pk0&index=18&list=PL6N5qY2nvvJE8X75VkXglSrVhLv1tVcfy)

In order to understand _hex_ and _type_ parameters read [Hash](https://github.com/liesware/coherence/wiki/Hash) 

## RSA

[spec](https://es.wikipedia.org/wiki/RSA)

Description:
Public-key cryptosystem

Problem:
Integer Factoriation

Uses:
Encrypt, digital signatures

* It only supports "type":"string"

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

def rsa(data_js, bits):
	req=json.loads(data_js)
	req["length"]=bits
	print "Send gen parameters : \n " + json.dumps(req) +"\n"
	data_js_n=sending(json.dumps(req))
	answ=json.loads(data_js_n)
	print "Recived  rsa gen: \n"+(json.dumps(answ)) +"\n\n\n"
	json_s=json_v='{ "version": 1 , "algorithm":"RSA", "type":"string","plaintext": "Hello world!", "hex":0,"privkey": "" ,"operation":"sign"}'
	req=json.loads(json_s)
	req["privkey"]=answ["privkey"]
	print "Send sign : \n " + json.dumps(req) +"\n"
	data_js_n=sending(json.dumps(req))
	answ_1=json.loads(data_js_n)
	print "Recived  sign done: \n"+(json.dumps(answ_1)) +"\n\n\n"
	json_v='{ "version": 1 , "algorithm":"RSA", "type":"string","plaintext": "Hello world!", "hex":0,"pubkey": "" ,"sign":"","operation":"verify"}'
	req=json.loads(json_v)
	req["pubkey"]=answ["pubkey"]
	req["sign"]=answ_1["sign"]
	print "Send verify : \n " + json.dumps(req) +"\n"
	data_js_n=sending(json.dumps(req))
	answ_2=json.loads(data_js_n)
	print "Recived  verify done: \n"+(json.dumps(answ_2)) +"\n\n\n"
	json_enc='{ "version": 1 , "algorithm":"RSA", "type":"string","pubkey": "" ,"operation":"enc", "plaintext":"Hello world!","hex":0 }'
	req=json.loads(json_enc)
	req["pubkey"]=answ["pubkey"]
	print "Send enc : \n " + json.dumps(req) +"\n"
	data_js_n=sending(json.dumps(req))
	answ_3=json.loads(data_js_n)
	print "Recived  enc done: \n"+(json.dumps(answ_3)) +"\n\n\n"
	json_dec='{ "version": 1 , "algorithm":"RSA", "type":"string","privkey": "" ,"operation":"dec", "plaintext":"" }'
	req=json.loads(json_dec)
	req["privkey"]=answ["privkey"]
	req["plaintext"]=answ_3["result"]
	print "Send dec : \n " + json.dumps(req) +"\n"
	data_js_n=sending(json.dumps(req))
	answ_3=json.loads(data_js_n)
	print "Recived  dec done: \n"+(json.dumps(answ_3)) +"\n\n\n"



rsa_gen='{ "version": 1 , "algorithm":"RSA", "operation":"gen" , "length": 0 }'
rsa(rsa_gen,1024)

```

In this example we generate a RSA key (1024 bits), sign and validate _"Hello world!"_ string, we enc and dec _"Hello world!"_ string.


***
The default hash function to sign is sha3_256, you can change by adding _"hash_sign"_ and can be one of  _{"sha3_512","sha3_384","sha3_256","sha3_224","sha_512","sha_384","sha_256","sha_224","sha_1","whirlpool"}_ 

***


Json to gen
```json
{ "version": 1 , "algorithm":"RSA", "operation":"gen" , "length": INT }
```

Json to sign
```json
{ "version": 1 , "algorithm":"RSA", "type":"string","plaintext": "your string", "hex":BOOL,"privkey": "your hex privkey" ,"operation":"sign"}
```

Json to verify
```json
{ "version": 1 , "algorithm":"RSA", "type":"string","plaintext": "your string", "hex":BOOL,"pubkey": "your hex pubkey" ,"sign":"your hex signature","operation":"verify"}
```

Json to enc
```json
{ "version": 1 , "algorithm":"RSA", "type":"string","pubkey": "your hex pubkey" ,"operation":"enc", "plaintext":"your string","hex":BOOL }
```

Json to dec
```json
{ "version": 1 , "algorithm":"RSA", "type":"string","privkey": "your hex privkey" ,"operation":"dec", "plaintext":"your enc hex string" }
```