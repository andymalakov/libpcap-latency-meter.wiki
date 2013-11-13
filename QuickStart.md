## Compile
###Ant users
Build using Apache Ant:
```
cd fix-latency-meter
ant build
```
###Maven users

TODO

### IntelliJ IDEA users

TODO

## Run
### Process network capture file

``cd bin
java -classpath ../target/fix-latency-meter-0.1.RC1.jar;../lib/jnetpcap.jar org.tinyfix.latency.LiveCaptureProcessor``


Then 

``java -classpath ../target/fix-latency-meter-0.1.RC1.jar;../lib/jnetpcap.jar org.tinyfix.latency.LiveCaptureProcessor 0 2509 271 2508 117  "(tcp src port 2509) or (tcp dst port 2508)"  latency.csv``