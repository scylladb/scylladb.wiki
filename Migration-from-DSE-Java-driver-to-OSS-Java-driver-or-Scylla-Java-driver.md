**It is always recommended to re-compile your application using the new driver. This way compiler will ensure that the code is compatible and can safely work new driver.**

# Main differences between DSE Java driver and OSS/Scylla Java drivers
1. DSE Java driver can be only used to connect to DSE. "Using the DSE Drivers against anything other than DataStax Enterprise server is a violation of the user license." [[1]](https://support.datastax.com/hc/en-us/articles/115005513246-DataStax-Drivers-for-Apache-Cassandra-VS-DataStax-DSE-Drivers)
2. DSE Java driver has Unified Authentication which enables LDAP and Kerberos integration. [[2]](https://docs.datastax.com/en/developer/java-driver-dse/1.8/manual/graph/)
3. DSE Java driver has support for Solr.
4. DSE Java driver has support for Graph. [[3]](https://docs.datastax.com/en/developer/java-driver-dse/1.8/manual/graph/)
5. DSE comes with a set of additional types to represent geospatial data: PointType, LineStringType, and PolygonType [[4]](https://docs.datastax.com/en/developer/java-driver-dse/1.8/manual/geo_types/)
6. DSE Java driver supports DSE specific protocol extentions DSE_V1 and DSE_V2. They are backwards compatible [[5]](https://docs.datastax.com/en/developer/java-driver-dse/1.8/manual/native_protocol/) and add support for Continuous Paging [[6]](https://www.datastax.com/dev/blog/dse-continuous-paging-tuning-and-support-guide) and backpressure.

"Currently, there are no performance differences between the OSS and
DSE Drivers, as DSE Drivers use the same core code as the OSS Drivers" [[1]](https://support.datastax.com/hc/en-us/articles/115005513246-DataStax-Drivers-for-Apache-Cassandra-VS-DataStax-DSE-Drivers)

# When a change in the code is required
In some cases recompilation won't be enough and some changes to the code will be necessary.
Using a class from any of the following packages will result in a code change:

* com.datastax.driver.dse
* com.datastax.driver.dse.auth
* com.datastax.driver.dse.geometry
* com.datastax.driver.dse.geometry.codecs
* com.datastax.driver.dse.graph
* com.datastax.driver.dse.search
* com.datastax.driver.dse.serde
* com.datastax.dse.graph.api
* com.datastax.dse.graph.api.predicates
* com.datastax.dse.graph.internal
* com.datastax.dse.graph.internal.serde
* com.datastax.dse.graph.internal.utils

In particular usage of DseCluster and DseSession would have to be changed to Cluster and Session.
Moreover usage of [ProtocolVersion](https://docs.datastax.com/en/drivers/java-dse/1.8/com/datastax/driver/core/ProtocolVersion.html) DSE_V1 or DSE_V2 would have to be changed to V4 or V5.
