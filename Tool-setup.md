# PRE-REQUISITES

* Openshift/Kubernetes API endpoints must be reachable from where this tool is run. It can be either a public or a private address but it must be reachable.
* Two authentication methods are supported user/password and context.
* Ansible with the Kubernetes modules.
* The jq utility which is available in most Linux distributions or can be downloaded for any OS from the project’s page: https://stedolan.github.io/jq/download/ . The utility must be in the $PATH.
* The bash shell.

# SETUP

1. [Download the package](https://github.com/f5devcentral/f5-bd-gslb-tool/tree/master/download), ie: gslb-tool-20200518.tar.gz

2. Unpack it: 

`tar zxvf gslb-tool-<release date>.tar.gz`

3. Change working directory to the gslb-tool’s created directory: 

`cd gslb-tools-<release date>`

4. For convenience, add gslb-tool's working directory in the $PATH shell variable:

`export PATH=$PATH:$PWD`

5. Edit the file vars/setup.yaml. The deployment settings.

The next variables apply to all Openshift clusters.

    #
    # DNS name configuration settings.
    #
    # BASE_DOMAIN: is the part of the part of the DNS domain name that is not delegated 
    #
    #              For example: f5bddemos.io
    #
    # GSLB_ZONE:   is the name prefixed to BASE_DOMAIN that is delegated
    #
    #
    GSLB_ZONE: gslb
    BASE_DOMAIN: f5bddemos.io
    #
    # If we have a route in our clusters named "www.mycompany.com/shop" gslb-tool will create:
    #
    # - A DNS record named www.gslb.mycompany.com returning the public IP addreses of the Openshift routers
    #   where we want the route to be exposed.
    # - A health check using www.mycompany.com in the Host field and "/shop" as the path.
    

    # backend defines the GSLB implementation to use,
    # At present this can only be "bigip" wihch makes use of BIG-IP DNS. "f5aas" for using F5 Cloud Services DNS LB is no longer supported.
    backend: bigip

    # When using bigip backend we need to define the BIG-IP with the DNS module where we will push the config.
    # Other BIG-IPs will be synchronized by belonging to the same synchronization group
    BIGIP_HOST: 192.168.200.27

The next variables define the topology of the deployments. GSLB Tool is quite flexible, it allows:

* Several container deployments with a single L7 router per deployment. This is the most typical scenario.
* Single container deployment with several L7 routers per deployment with or without route sharding.
* Any combination of the above. For example: deployment A may have one router, deployment B may have two routers with route sharding and deployment C could have 3 routers without route sharding.

The next picture shows some topology possibilities:

![Topology possibilities](https://raw.githubusercontent.com/f5devcentral/f5-bd-gslb-tool/master/diagrams/Diagram%20Topology%20possibilities.png)

Each deployment L7 router's public address will have a name (might match or not Openshift's router/K8s ingress controller name), named **dRouter** for short. These topology variables are indexed by the **dRouter** names:

* **apiEndpoint**: contains the URL of the apiEndpoint of each dRouter. Deployments with several routers will have the same URL for different dRouters.

* **publicAddress**: contains the public IP addresses (host names should not be used) that is exposing each l7router to the Internet. These IPs are unique for each l7router. In the examples below each cluster has a single address and we use in all cases the same `default` identifier. 

* **resourceType**: Contains the Kubernetes resource type from which to gather the L7 routes for each l7router. At present these are: Openshift "Route" and Kubernetes "Ingress_v1beta1" for Ingress/v1beta1

An example using a typical scenario is shown next:

    apiEndpoint:
      onprem: "https://10.105.250.10:8443"
      cloud1: "https://80.243.23.45:8443"
      cloud2: "https://75.12.250.28:8443"
 
    publicAddress:
      onprem: 
        default: 1.0.0.1
      cloud1: 
        default: 2.0.0.1
      cloud2: 
        default: 3.0.0.1

    resourceType:
      onprem: "Route"
      cloud1: "Route"
      cloud2: "Ingress_v1beta1"

For more elaborated examples, see the last section of this page.

6. Edit the file vars/credentials.yaml and fill the following variables.

Openshift/K8s user and password or context. One dictionary entry for each dRouter.
    
    k8s_user: 
      onprem: user1
      cloud2: user3
    k8s_pass:
      onprem: password1
      cloud2: password3
    
    k8s_context:
      cloud1: cloud1-context
         
User and password for the BIG-IP account:

    GSLB_USER: admin
    GSLB_PASS: password

# SETUP VALIDATION

To verify that the configuration files are properly setup, run the gslb-tool-init. This will also verify that all the necessary dependencies are in place. 

`gslb-tool-verify`

If all checks succeed you will see a similar message to the next one at the end of the command run.

```
>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>
>>> gslb-tool-verify: All checks have succeeded. The tool is ready to be used.
>>> gslb-tool-verify: Please use the gslb-tool-setup-update command to store&log the changes.
>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>
```

As suggested by the tool, it is advised to use `gslb-tool-setup-update`. When using git, this will store the new infrastructure configuration `vars/setup.yaml` in the repository.


 
# CONFIGURATION EXAMPLES

See next a list of configuration example:

* [AWS configuration example with Availability Zones](https://github.com/f5devcentral/f5-bd-gslb-tool/wiki/Additional-Info:-AWS-config)






