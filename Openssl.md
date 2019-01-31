In process

### Generate RSA keys

* openssl genrsa -out rsa.pem 1024
* openssl rsa -in rsa.pem -pubout -outform pem -out rsa-pub.out

### From Openssl to Coherence priv key

* openssl pkcs8 -nocrypt -in rsa.pem -inform PEM -topk8 -outform DER -out rsa.der
* cat rsa.der | xxd -ps | paste -s -d '' > rsa.der.hex

### From Openssl to Coherence pub key
* openssl rsa -in rsa.pem -pubout -outform DER -out rsa-pub.der
* cat rsa-pub.der | xxd -ps | paste -s -d '' > rsa-pub.der.hex