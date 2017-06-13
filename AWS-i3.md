## Status and summary:

* Scylla official AMIs are currently not supported with i3 instances.

* i3 instances are fully supported in the master branch, but none of the released versions support i3 instances properly.

* To be clear, in terms of code, any version of Scylla can be used with i3 instances - and we do have production users using versions as early as 1.6. The issues revolve around configuration and auxiliary infrastructure (like kernel). 

* Users willing to apply that configuration manually can use the information provided in this page to take their i3 instances to production grade.


