# Intro
For maximal compatibility with the Java implementation, urchin would support the same MBeans.

# By Objects
## By MBean
|Mbean|method|API|
|-----|------|---|
|StorageServiceMBean|getCurrentGenerationNumber|/storage/generation_number/current|
|CommitLogMBean||
|GossiperMBean|||
|EndpointSnitchInfoMbean|||
|MessagingServiceMBean|||

## By Metrics
|Metrics|method|API|Multi|
|-----|------|---|----|
| StressMetrics ||||
| SEPMetrics ||||
| FileCacheMetrics ||||
| CQLMetrics ||||
| DroppedMessageMetrics ||||
| CommitLogMetrics ||||
| ReadRepairMetrics ||||
| CacheMetrics ||||
| KeyspaceMetrics ||||
| CASClientRequestMetrics ||||
| ThreadPoolMetrics ||||
| ClientMetrics ||||
| ColumnFamilyMetrics ||||
| HintedHandoffMetrics ||||
| LatencyMetrics ||||
| ClientRequestMetrics ||||
| StorageMetrics ||||
| CompactionMetrics ||||
| ConnectionMetrics ||||
| StreamingMetrics ||||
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
* ColumnFamilyStoreMBean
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