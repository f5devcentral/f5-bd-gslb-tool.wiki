Once you have committed your project into GSLB, the verification should contemplate the following steps:

* Verify that all the members of all the pools are in Green state. See below a screenshot of an example.
* Before delegating the the production DNS records into F5 CloudServices it is advised to verify the operation. Two strategies are recommended:
  * Create a private DNS instance or DNS view which has the DNS delegation and point your resolver to this staging DNS. This is the ideal option because it doesn't require additional changes in the openshift clusters.
  * Alternatively, run a DNS lookup tool using F5 CloudServices DNS servers: `ns1.f5cloudservices.com` and `ns2.f5cloudservices.com`

![Screenshot of a pool with green status](https://raw.githubusercontent.com/f5devcentral/f5-bd-gslb-tool/master/images/screenshot-pool-status.png)


