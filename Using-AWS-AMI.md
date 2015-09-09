To start a cluster

1. Step 1: Choose an Amazon Machine Image (AMI) 
    1.  My AMI (select AMI), 
1. Step 2: Choose an Instance Type
    1. Select m4.xlarge or higher, 
1. Step 3: Configure Instance Details  
    1.  Number of instances : 3
    1.  Advanced Details, User data   
`    --clustername sl`  
`    --totalnodes 3`  
`    --version community`  
`    --rpcbinding`
1. Step 4: Add Storage
    1. Add New Volumne: /dev/sdb
    1. Add New Volumne: /dev/sdc
1. ...
