In this page we show the vars/setup.yaml topology configuration for a typical AWS deployment with a two-tier LB arrangement shown in the next picture:

![Typical AWS arrangement](https://raw.githubusercontent.com/f5devcentral/f5-bd-gslb-tool/master/diagrams/Diagram%20AWS%20LB%20arrangement.png)

The next snip shows the vars/setup.yaml topology configuration of such deployment plus an On-premises cluster. Please note that the different Availability Zones are treated independently because they have different dRouter names (aws1-az1, aws1-az2, aws1-az3). In next releases it is planned to also allow to handle the different Availability Zones as a single dRouter with multiple IPs.

    apiEndpoint:
       onprem: "https://10.105.250.10:8443"
       aws1-az1: "https://api.ocp.mycompany.com:6443"
       aws1-az2: "https://api.ocp.mycompany.com:6443"
       aws1-az3: "https://api.ocp.mycompany.com:6443"
    
    publicAddress:
       onprem: "12.202.33.146"
       aws1-az1: "13.28.76.70"
       aws1-az2: "13.29.30.17"
       aws1-az3: "13.14.35.34"

**IMPORTANT NOTE**:  by default the Openshift installer creates Classic ELBs. These are not suitable for GSLB given that AWS doesn't guaranteed that the public addresses will be static. It is advised to use Network ELBs instead. Please also note that at present using AWS' Classic to Network ELB migration tool doesn't work very well and requires manual tweaks.


