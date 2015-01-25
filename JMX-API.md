# JMX API
The purpose of the JMX API is to supply a JMX client the necessary functionality they have with a java implementation.

# Solutions alternatives
### Java proxy
In this approach, there will be an integrated API for the server
will be a standalone java application that will expose a JMX MBeans and that would query the system API. The java proxy can co-locate on the same machine or placed on a different node.

### Java library
Run the jvm as a shared library from the C++ code, opening a JVM and use its JMX capabilities.

### C++ protocol implementation
Implement the RMI protocol in C++
The java RMI spec can be found:
[http://docs.oracle.com/javase/8/docs/platform/rmi/spec/rmiTOC.html RMI spec]

JConsole uses by default either RMI/JRMP or RMI/JRMP over SSL.
[JMX standard](https://www.jcp.org/en/jsr/detail?id=160)

nodetools support SSL as describe here:
https://support.datastax.com/entries/43692547-Step-by-step-instructions-for-securing-JMX-authentication-for-nodetool-utility-OpsCenter-and-JConsol



#### Security
JMX security. Namely the Java Secure Socket Extension (JSSE), the Simple Authentication and
Security Layer (SASL), and the Java Authentication and Authorization Service
(JAAS)
#### Serialization
The protocol is based on the java Object Serialization Stream Protocol.
https://docs.oracle.com/javase/7/docs/platform/serialization/spec/protocol.html
