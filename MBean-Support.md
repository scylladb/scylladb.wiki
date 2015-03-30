# Intro
For maximal compatibility with the Java implementation, urchin would support the same MBeans.

# By Mbean

# NodeTool functionality
## Info
* StorageServiceMBean:
  * isInitialized
  * getLocalHostId
  * isRPCServerRunning
  * isNativeTransportRunning
  * getLoadString
  * getCurrentGenerationNumber
  * getTokens
* RuntimeMXBean
  * getUptime
* MemoryMXBean
  * getHeapMemoryUsage
*ColumnFamilyStoreMBean
  * getColumnFamilyMetric
  * getColumnFamilyName
* ColumnFamilies
  * IndexColumnFamilies
* EndpointSnitchInfoMBean
  * getDatacenter
  * getRack
* CacheServiceMBean

Metric object:

* StorageMetrics
  * exeption

* CacheMetrics