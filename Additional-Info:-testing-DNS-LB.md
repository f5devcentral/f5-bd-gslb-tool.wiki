**Note**: this page only shows the steps when using F5 Cloud Services. The steps for BIG-IP DNS are similar.

Once you have committed your project into GSLB, the verification should contemplate the following steps:

* Verify that all the members of all the pools are in Green state. Also verify that the ratio is set to the expected value. See below a screenshot of an example.
* Before delegating the the production DNS records into F5 CloudServices it is advised to verify the operation. Two strategies are recommended:
  * Create a private DNS instance or DNS view which has the DNS delegation and point your resolver to this staging DNS. This is the ideal option because it doesn't require additional changes in the openshift clusters while performing a real-world test.
  * Alternatively, run a DNS lookup tool using F5 CloudServices DNS servers: `ns1.f5cloudservices.com` and `ns2.f5cloudservices.com`

There are other strategies possible such as creating routes with the GSLB zone in the Openshift cluster but it is not suggested because of the administrative overhead implied and because it requires modifying the Openshift clusters.

![Screenshot of a pool with green status](https://raw.githubusercontent.com/f5devcentral/f5-bd-gslb-tool/master/images/screenshot-pool-status.png)


