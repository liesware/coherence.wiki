# Welcome to the Coherence wiki!
<pre>
 _______  _____  _     _ _______  ______ _______ __   _ _______ _______
 |       |     | |_____| |______ |_____/ |______ | \  | |       |______
 |_____  |_____| |     | |______ |    \_ |______ |  \_| |_____  |______
</pre>
"Privacy is the power to selectively reveal oneself to the world."

* https://www.activism.net/cypherpunk/manifesto.html

## Overview
Coherence is a TCP server which provides an json interface to perfom cryptographic operations like encrypt, digital signatures, key exchage, message authentication code, random numbers, hash functions. Basically kind of HSM core features.

## Why?
Well, I have been working with cryptographic libs like cryptopp, so when I started to program on node.js . I realized that I did not have full featured lib on node.js like cryptopp, on node.js exist a lot of libs which give you almost what you need, so that a dependency problem could exist between libs. 

On the other hand some of them are openssl wrappers or they are written on pure javascript, for lightweight apps are ok. When the concurrent connections increase it could be not nice, because you could have a performance problem with cryptographic operations. 
  
And finally each lib has its own API which depends on what language was made, it can not be used like a standard.

In summary there was not a lib like cryptopp, possible not nice performance/dependency problem and lack of standard.

## How?
There are many good ideas to resolve this problem, but the big choice was create an V8 module or create a TCP server. TCP server won.

1. Program on C and C++
2. Create an interface to cryptopp.
3. Use libuv to manage connections.
4. Use rapidjson to parse.

With these points we have a cryptographic server, better performance and standard to access to the API  to perform  cryptographic operations. The best is that you can use your favorite language programming, it is easy to integrate, it is easy to use and... the migration is almost painless.

## Expected Future
I expect that it could be a disruptive technology.

## So, What?
Welcome to Coherence Cryptographic Server, an alternative to HSM core features.

 
