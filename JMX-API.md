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
JConsole uses by default either RMI/JRMP or RMI/JRMP over SSL.
https://www.jcp.org/en/jsr/detail?id=160