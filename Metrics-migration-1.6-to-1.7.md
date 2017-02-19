## Metrics change
In Scylla version 1.7 we completed a major migration of our metrics reporting. 

The main change was moving away from collectd as the main reporting mechanism and uses a general metric layer with multiple interfaces. We still support collectd, but now Prometheus is the preferred way for metrics reporting.

When doing this move to the general layer, we made changes to the names. We moved away from the collectd naming convention, to a form more like Prometheus.

Each metric belongs to a group (in collectd it is mapped to an instance) and has a name (collect type_instance), the number of collectd types was reduced, and for the most part, it's either gauge or derived.

Labels are now supported in Prometheus, in collectd, label values are concatenated to the the type_instance.

### Collectd type change
-------
| Version 1.6 | Version 1.7|
-----------------
|||
------------------