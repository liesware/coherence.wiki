In order to understand _hex_ and _type_ parameters read [HASH](https://github.com/liesware/coherence/wiki/Hash)

## Qtesla

[spec](https://qtesla.org/)

Description:
Post-quantum public-key cryptosystem

Problem:
Decisional R-LWE problem

Uses:
Digital signatures

* It only supports "type":"string"

# How to ???

```python
import requests
import json
import os,binascii

def sending(message):
	url = 'http://127.0.0.1:6613/'
	response = requests.post(url, data=message)
	print response.content
	return response.content

message="Hello world !"
qesla_gen='{"version":1,"algorithm":"QTESLA", "operation":"gen" ,"parameter":"qteslai"}'
qtesla_sign='{"version":1,"algorithm":"QTESLA", "operation":"sign", "type":"string" ,"parameter":"qteslai"}'
qtesla_v='{"version":1,"algorithm":"QTESLA", "operation":"verify", "type":"string" ,"parameter":"qteslai"}'


answ=json.loads(qesla_gen)
data_js_n=sending(json.dumps(answ))
answ=json.loads(data_js_n)
print "Recived: \n" + data_js_n +"\n"
json1=json.loads(qtesla_sign)
json1["privkey"]=answ["privkey"]
json1["plaintext"]=message
data_js_n=sending(json.dumps(json1))
answ1=json.loads(data_js_n)
print "Recived: \n" + data_js_n +"\n"
json2=json.loads(qtesla_v)
json2["pubkey"]=answ["pubkey"]
json2["plaintext"]=message
json2["sign"]=answ1["sign"]
data_js_n=sending(json.dumps(json2))
answ2=json.loads(data_js_n)
print "Recived: \n" + data_js_n +"\n"

```

In this example we generate a Qtesla key (qteslai), sign and validate "Hello world!" string.

On _"parameter"_ can be one of _{"qteslai","qteslaiiisize","qteslaiiispeed"}_

***
Json to gen
```json
{"version":1,"algorithm":"QTESLA", "operation":"gen" ,"parameter":"qtesla flavor"}
```

Json to sign
```json
{"version":1,"algorithm":"QTESLA", "operation":"sign", "type":"string" ,"parameter":"qtesla flavor", 
"plaintext":"your string",  "hex":BOOL , "privkey": "your hex privkey"}
```

Json to verify
```json
{"version":1,"algorithm":"QTESLA", "operation":"verify", "type":"string" ,"parameter":"qtesla flavor", 
"plaintext":"your string",  "hex":BOOL , "pubkey": "your hex pubkey", "sign":"your hex signature"}
```
