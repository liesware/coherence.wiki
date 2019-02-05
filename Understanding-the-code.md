# Overview
In this page we are going to explain/describe the coherence's code, this code is built with the help of:

* [argon2](https://github.com/P-H-C/phc-winner-argon2)
* [cryptopp](https://github.com/P-H-C/phc-winner-argon2)
* [libntru](https://github.com/tbuktu/libntru)
* [liboqs](https://github.com/open-quantum-safe/liboqs/)
* [libuv](https://github.com/libuv/libuv)
* [rapidjson](https://github.com/Tencent/rapidjson)

## params.h
* It defines (with preprocessor) which algorithms are going to supported
* It defines info_log structure to store the log data
* It defines params structure to help to parse json data and share it with the functions 

## coherence.c

In this file is main function. We create a tcp server with libuv, validate the input, create the logs output and send the client's input to be parsed. 

* _main()_ displays the banner, create the tcp server, starts the event loop and call _on_new_connection()_
* _on_new_connection()_ accepts the clients, calls _alloc_buffer()_ and _on_read()_
* _alloc_buffer()_ creates the buffer to store client's input
* _on_read()_ reads data from socket, starts t
  * _if (nread < 0)_ an error on  reading socket data
  * _if (nread >= 0)_ data is read, creates log info, validate the buffer with _ok_buff()_,if the buffer isn't ok close the connection, if the buffer is ok sends the input to _PARSING()_ , writes the answer, _parse_log_ cleans the log structure and prints the log.

## parsing.c

  

