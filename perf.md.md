Performance Engineering
===================

Tools
-------------
- [jvisualvm](https://docs.oracle.com/javase/8/docs/technotes/tools/unix/jvisualvm.html)
- [Apache JMeter](http://jmeter.apache.org/)
- [RabbitMQ Management Plugin](https://www.rabbitmq.com/management.html)

Computing Resources
-------------
```bash
$ nproc 
4
$ cat /proc/meminfo
MemTotal:        8011216 kB
$ uname -m
x86_64
$ cat /etc/*-release
CentOS Linux release 7.2.1511 (Core) 
```

samples of input
-------------
[bash-json.tar.gz](files/bash-json.tar.gz)

Performance Test Results
-------------

| concurrent threads/sec  |  array length in request body | message rate  | response time graph  | cpu/mem  |
|---|---|:---:|:---:|:---:|
| 500  | 1  | [<img src="images/500-1-rabbit.png" width="60" height="60" />](images/500-1-rabbit.png)  |  [<img src="images/500-1-jmeter.png" width="60" height="60" />](images/500-1-jmeter.png) | [<img src="images/500-1-jvm.png" width="60" height="60" />](images/500-1-jvm.png)  |
| 500  |  10 |   |   |   |
| 500  |  100 |   |   |   |