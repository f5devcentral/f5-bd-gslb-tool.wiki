Welcome to the **F5 CloudServices's GSLB tool** wiki!

GSLB tool allows the automatic creation of GSLB DNS entries in [F5 CloudServices](https://clouddocs.f5.com/cloud-services/latest/)' DNS LB service. This DNS LB service is a SaaS offering thus allowing to provision GSLB in minutes without provisioning of new infrastructure.

GSLB tool automatically retrieves Layer 7 routes (ie: https://www.mycompany.com/shop) from your infrastructure and automatically generates the GSLB configuration. The tool has several utilities which allow the move the workloads across the different deployments.

At present this tool focuses in Openshift clusters and [Route resources](https://docs.openshift.com/container-platform/3.11/architecture/networking/routes.html#route-types) but it could be easily extended to support any other Kubernetes with Ingress resources.

GSLB tool doesn't require any special installation. It is a set of Ansible playbooks and roles to allow  automation happen with a large degree of flexibility. The different members of a DevOps team can have the tool in their laptops and share the source of truth (desired configuration) in a github repository. The overall architecture can be seen in the next diagram.




