Performance Engineering
===================

Tools
-------------
- [jvisualvm](https://docs.oracle.com/javase/8/docs/technotes/tools/unix/jvisualvm.html)
- [Apache JMeter](http://jmeter.apache.org/): [remrem-publish.jmx](files/remrem-publish.jmx)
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

Tomcat Config
-------------
apache-tomcat-7.0.69/conf/server.xml
```bash
<Connector port="8080" maxThreads="1500" protocol="org.apache.coyote.http11.Http11NioProtocol"
               connectionTimeout="20000"
               redirectPort="8443" />
```

Input Samples
-------------
The messages used in the tests are duplicated from
```
{
  "1measdfasfta": {
    "type": "EiffelActi\"\"vityStartedEvent",
    "version": "1.0",
    "time": 1234567890,
    "domainId": "example.domain",
    "id": "aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeee0^^^^"
  },
  "data": {
    "executionUri": "https://my.jenkins.host/myJob/43",
    "liveLogs": [
      {
       "name": "My build log",
       "uri": "file:///tmp/logs/data.log"
      }
    ]
  },
  "links": {
    "activityExecution": "aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeee1",
    "previousActivityExecution": "aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeee2"
  }
}
```
More input samples can be found in [bash-json.tar.gz](files/bash-json.tar.gz).

Performance Test Results
-------------

| concurrent threads/sec  |  array length in request body | message rate  | response time graph  | cpu/mem  |
|---|---|:---:|:---:|:---:|
| 500  | 1  | [<img src="images/500-1-rabbit.png" width="60" height="60" />](images/500-1-rabbit.png)  |  [<img src="images/500-1-jmeter.png" width="60" height="60" />](images/500-1-jmeter.png) | [<img src="images/500-1-jvm.png" width="60" height="60" />](images/500-1-jvm.png)  |
| 500  |  10 | [<img src="images/500-10-rabbit.png" width="60" height="60" />](images/500-10-rabbit.png)  |  [<img src="images/500-10-jmeter.png" width="60" height="60" />](images/500-10-jmeter.png) | [<img src="images/500-10-jvm.png" width="60" height="60" />](images/500-10-jvm.png)  |
| 500  |  100 | [<img src="images/500-100-rabbit.png" width="60" height="60" />](images/500-100-rabbit.png)  |  [<img src="images/500-100-jmeter.png" width="60" height="60" />](images/500-100-jmeter.png) | [<img src="images/500-100-jvm.png" width="60" height="60" />](images/500-100-jvm.png)  |

**Note** that the message rate did not reach 50k/sec as we expected and that the response time of the HTTP calls became slow (6 -7 seconds). We believe that we reach the performance bottleneck under the current computing resources.