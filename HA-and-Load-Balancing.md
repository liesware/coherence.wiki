# HA and Load Balancing

In order to scale Coherence , we need to consider these facts:
* Coherence is stateless
* Coherence closes the connection only when we client closes the connection
* Coherence uses a buffer size of suggested_size [65536](http://docs.libuv.org/en/v1.x/handle.html)
* Coherence receives data in one-shot and performs the operation

The balance algorithm depends on if your code keeps the connection open or close on each operation.
For [HAPROXY](https://www.haproxy.com/blog/load-balancing-affinity-persistence-sticky-sessions-what-you-need-to-know/)
If the client close the connection on each request roundrobin works fine. 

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
    balance roundrobin
    default_backend Coherence-HA

backend Coherence-HA
    option tcp-check
    server node1 127.0.0.1:6614 check port 6614
    server node2 127.0.0.1:6615 check port 6615
```

***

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
    balance source
    hash-type consistent
    #stick-table type ip size 50k expire 60m
    #stick on src
    default_backend Coherence-HA

backend Coherence-HA
    option tcp-check
    server node1 127.0.0.1:6614 check port 6614
    server node2 127.0.0.1:6615 check port 6615
```