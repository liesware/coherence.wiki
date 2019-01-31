In process

## RSA

### Generate RSA keys

On Openssl:

* openssl genrsa -out rsa.pem 1024
* openssl rsa -in rsa.pem -pubout -outform pem -out rsa-pub.out

On Coherence:

```json
{ "version": 1 , "algorithm":"RSA", "operation":"gen" , "length": 1024 }
```

### From Openssl to Coherence priv key

* openssl pkcs8 -nocrypt -in rsa.pem -inform PEM -topk8 -outform DER -out rsa.der
* cat rsa.der | xxd -ps | paste -s -d '' > rsa.der.hex

### From Openssl to Coherence pub key
* openssl rsa -in rsa.pem -pubout -outform DER -out rsa-pub.der
* cat rsa-pub.der | xxd -ps | paste -s -d '' > rsa-pub.der.hex

### From Coherence to Openssl priv key
* cat crsa.der.hex | xxd -r -p - > crsa.der
* openssl rsa -inform der -outform pem -in crsa.der -out crsa.pem

### From Coherence to Openssl pub key
* cat crsa-pub.der.hex | xxd -r -p - > crsa-pub.der
* openssl rsa -inform der -outform pem -pubin -in crsa-pub.der -out crsa-pub.pem

