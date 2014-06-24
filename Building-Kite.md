There are some basic notes at https://github.com/kite-sdk/kite/blob/master/README.md

### Running Tests on Mac

The tests run slowly on Mac, possibly due to [ZOOKEEPER-1476](https://issues.apache.org/jira/browse/ZOOKEEPER-1476) and/or [ZOOKEEPER-1661](https://issues.apache.org/jira/browse/ZOOKEEPER-1661). You can work around this by disabling IPv6 when running the tests:

```bash
mvn test -Djava.net.preferIPv4Stack=true
```