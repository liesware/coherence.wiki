# HA and Load Balancing

In order to scale Coherence , we need to consider these facts:
* Coherence is stateless
* Coherence closes the connection only when we client closes the connection
* Coherence uses a buffer size of suggested_size [65536](http://docs.libuv.org/en/v1.x/handle.html)
* Coherence receives data in one-shot and performs the operation

The balance algorithm depends on if your code keeps the connection open or close on each operation.

```
global
    log         127.0.0.1 local2
    chroot      /var/lib/haproxy
    pidfile     /var/run/haproxy.pid
    maxconn     4000
    tune.bufsize 128000
    user        haproxy
    group       haproxy
    daemon
    stats socket /var/lib/haproxy/stats

frontend Coherence
    bind 0.0.0.0:6613
    mode tcp
    option tcplog
    timeout client  1m
    #stick-table type ip size 50k expire 60m
    #stick on src
    balance source
    hash-type consistent
    default_backend Coherence-HA

backend Coherence-HA
    option tcp-check
    server node1 127.0.0.1:6614 check port 6614
    server node2 127.0.0.1:6615 check port 6615
```