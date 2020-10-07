# DNS Setup

In this section we describe the typical arrangement of DNS with the GSLB service in production.

Note that any GSLB solution requires that infrastucture's DNS server delegates a GSLB zone (subdomain) to the GSLB service. This is not needed for testing purposes. We can use the GSLB service and verify it works appropriately by querying directly the GSLB service.

An Openshift cluster typically has its own domain, for the applications, for example:
`*.apps.<cluster name>.mycompany.com`
On the other hand end users don’t use such long names for the applications and instead they would use instead:
`www.mycompany.com`
where www is typically reachable in the cluster as `www.<apps>.<mycluster>.mycompany.com` as well.
This scenario is typically setup as follows in DNS:

A customer doesn't really use such a long name and instead it queries for `www.mycompany.com`. The DNS setup is typically setup in a way that the following resolution happens:

![Typical DNS resolution without GSLB](https://raw.githubusercontent.com/f5devcentral/f5-bd-gslb-tool/master/diagrams/Diagram%20non%20GSLB%20resolution.png)

In the case the customer has several clusters the application’s main DNS names will contain CNAME records for each cluster, possibly weighted round robin. This type of solutions lack:

* Comprehensive health checking monitoring.
* Automation and integration with the Openshift cluster.
* Ability to shift workloads across clusters swiftly.

F5 Cloud Services provides these features in an Anycast infrastructure around the globe with the ease of a Software As A Service solution which doesn’t require infrastructure modifications. This DNS
When using F5 Cloud Services’ DNS LB the DNS resolution will look as follows:

![Typical DNS resolution with GSLB](https://raw.githubusercontent.com/f5devcentral/f5-bd-gslb-tool/master/diagrams/Diagram%20GSLB%20resolution.png)

The overall DNS setup can be seen in the next diagram:

![Overall DNS setup](https://raw.githubusercontent.com/f5devcentral/f5-bd-gslb-tool/master/diagrams/Diagram%20overall%20DNS%20setup.png)

# INFRASTRUCTURE LOAD BALANCERS (two Tier arrangement)

Please note that GSLB tool is not tied to any specific Openshfit Router implementation. GSLB tool can use either RedHat's default Router implementation, BIG-IP, any other implementation or a combination of these.

By default, when deploying Openshift it instantiates it's own router and when using any of the supported public Clouds it also deploys a frontend L4 load balancer, thus creating a two-layer load balancer arrangement:

![Default 2-Tier Openshift LB arrangement](https://raw.githubusercontent.com/f5devcentral/f5-bd-gslb-tool/master/diagrams/Diagram%20default%20LB%20arrangement.png)

F5 BIG-IP can also be used as external/infrastructure L4 load balancer but it is more profitable to use F5 BIG-IP in a single-tier arrangement which simplifies the overall deployment. This is described below.

## AWS

In the case of AWS, by default the first layer of Load Balancing is implemented by ELB of type Classic. This type of Load Balancer has the drawback that doesn’t provide static IP addresses. It is recommended to migrate from ELB Classic to ELB Network type. Otherwise if there is an AWS reconfiguration or failure the cluster will not be reachable because the public IP addresses have changed.

For the configuration of gslb-tool for AWS, please see the [AWS Configuration example page](https://github.com/f5devcentral/f5-bd-gslb-tool/wiki/Configuration-example---AWS).

# SIMPLIFIED LOAD BALANCER SETUP WITH F5 BIG-IP

Openshift allows to use other routers replacing the default router. When using F5 BIG-IP it is possible to have a single tier of load balancers where the F5 is exposed directly to the Internet and also performs L7 routing including SSL off-loading.

A BIG-IP in Openshift not just eliminates the two-tier arrangement but eliminates further layers and latencies by implementing, WAF, Anti-DoS, IP intelligence or any other feature implemented by BIG-IP. This overall setup is shown in the next figure.

![BIG-IP arrangement in Openshift](https://raw.githubusercontent.com/f5devcentral/f5-bd-gslb-tool/master/diagrams/Diagram%20BIG-IP%20LB%20arrangement.png)

Note that although in the picture above only two public IPs are used, a single BIG-IP cluster can be setup in Active-Active mode, with one BIG-IP per Availability Azone (with up to 8 BIG-IPs per cluster).