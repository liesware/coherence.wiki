## Basic Rules
1- when you send a json to Coherence, it only accepts:
> alphanum + "!\"#$%&\'()*+,-./:;<=>?@[\\]^_`{|}~  "

almos ascii 

## Hash
Attributes:
1. version (integer): value (1)
2. algorithm (string): value (SHA3_512, SHA3_384, SHA3_256, SHA3_224, SHA_512, SHA_384, SHA_256, SHA_224, SHA_1 ,WHIRLPOOL , BLAKE2B)
3. type (string) : value (string)
* plaintext (string): values (string, message to be hashed)
* hex (integer, optional): values (0,1)
3. type (file) : value (file)
* file (string): values (string, file to be hashed)

###Example
Apply hash sha3_512 to hex string "616263"
> {"version":1,"algorithm":"SHA3_512","type":"string","plaintext":"616263","hex":1}

Apply hash sha3_512 to hex string "mayhem"
> {"version":1,"algorithm":"SHA3_512","type":"string","plaintext":"mayhem","hex":0}

Apply hash sha3_512 to hex string "mayhem"
> {"version":1,"algorithm":"SHA3_512","type":"string","plaintext":"mayhem"}

Apply hash sha3_512 to file "mayhem.txt"
> {"version":1,"algorithm":"SHA3_512","type":"file","file":"mayhem.txt"}
