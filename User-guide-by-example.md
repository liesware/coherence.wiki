## Basic Rules
When you send a json to Coherence, it only accepts (something like base64):
> alphanum + "!\"#$%&\'()*+,-./:;<=>?@[\\]^_`{|}~  "

## Hash
* algorithm: (SHA3_512, SHA3_384, SHA3_256, SHA3_224, SHA_512, SHA_384, SHA_256, SHA_224, SHA_1 ,WHIRLPOOL , BLAKE2B)

Apply hash sha3_512 to hex string "616263"
> {"version":1,"algorithm":"SHA3_512","type":"string","plaintext":"616263","hex":1}

Apply hash sha3_512 to string "mayhem"
> {"version":1,"algorithm":"SHA3_512","type":"string","plaintext":"mayhem","hex":0}

Apply hash sha3_512 to string "mayhem"
> {"version":1,"algorithm":"SHA3_512","type":"string","plaintext":"mayhem"}

Apply hash sha3_512 to file "mayhem.txt"
> {"version":1,"algorithm":"SHA3_512","type":"file","file":"mayhem.txt"}

* Note: Hex strings , first are decode and then applies hash function

# Rand numbers
* algorithm: (RAND_RP, RAND_AUTO, RAND_RDRAND)

Generate  12 bytes with RAND_RP without entropy
> {"version":1,"algorithm":"RAND_RP","length":12}

Generate  12 bytes with RAND_RP with entropy using /dev/urandom 
> {"version":1,"algorithm":"RAND_RP","length":12,"entropy":0}

Generate  12 bytes with RAND_RP with entropy using /dev/random 
> {"version":1,"algorithm":"RAND_RP","length":12,"entropy":1}

Generate  12 bytes with RAND_RP without entropy
> {"version":1,"algorithm":"RAND_RP","length":12,"entropy":2}

* Note: RAND_RDRAND does not need entropy

