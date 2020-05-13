In this page we show the vars/setup.yaml topology configuration for a typical AWS deployment with a two-tier LB arrangement shown in the next picture:

![Typical AWS arrangement](https://raw.githubusercontent.com/f5devcentral/f5-bd-gslb-tool/master/diagrams/Diagram%20AWS%20LB%20arrangement.png)

The next snip shows the vars/setup.yaml topology configuration of such deployment plus an On-premises cluster. Where the onprem default deployment has only a single (default) public address and the AWS1 cluster has 3 public addresses in 3 different Availability Zones (az1, az2, az3). 

    apiEndpoint:
       onprem: "https://10.105.250.10:8443"
       aws1: "https://api.ocp.mycompany.com:6443"
    
    publicAddress:
       onprem: 
         default: "12.202.33.146"
       aws1: 
         az1: "13.28.76.70"
         az2: "13.29.30.17"
         az3: "13.14.35.34"

**IMPORTANT NOTE**:  by default the Openshift installer creates Classic ELBs. These are not suitable for GSLB given that AWS doesn't guaranteed that the public addresses will be static. It is advised to use Network ELBs instead. Please also note that at present using AWS' Classic to Network ELB migration tool doesn't work very well and requires manual tweaks.


