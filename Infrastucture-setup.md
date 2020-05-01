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

# INFRASTRUCTURE LOAD BALANCERS

