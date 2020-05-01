# OVERVIEW

The GSLB tool configures F5 Cloud Services DNS LB (GSLB) automatically by means of using F5 Cloud Services’s and Openshift/K8s declarative APIs. The operations are performed using a set of Ansible roles and playbooks wrapped in shell commands for convenience.

This tool never modifies the state of the Openshift/Kubernetes deployments, it just enquires them (read-only operations).

This tool operates with a project/namespace granularity, meaning that when using the project-* commands these operates with all the Routes declared for the given project/namespace in the given dRouter.

The project-* commands query the Openshift/K8s deployments and manipulate the source of truth where the desired state of all projects/namespaces and Openshift/K8s deployments which we want to publish into GSLB. We can perform as many operations as desired with the project-* commands without modifying the GSLB configuration. Once we are satisfied with the desired state, we will use the gslb-commit command to publish the desired state. 

The gslb-commit command will perform all changes or will not perform any (atomic behavior) and after successful completition a copy of the previous state is saved to allow easy rollback operation if desired.

Note that the gslb-commit and gslb-rollback commands perform operations using the whole desired state, in all the project/namespaces defined in the desired state.

The overall operation on the GSLB desired state is shown in the next diagram.

![GSLB tool overview](https://raw.githubusercontent.com/f5devcentral/f5-bd-gslb-tool/master/diagrams/Diagram%20usage%20overview.png)

# SAMPLE USAGE

The next is a script of gslb-tool’s commands showing typical usage of these. Detailed description of how these work is shown in the next section.

    # We start from a blank state. Nothing has been configured in GSLB.
    
    # Retrieve the routes of project “shop” from the on premises deployment
    project-retrieve shop onprem

    # Copy the routes from shop/onprem and assume these will also be in aws
    project-populate shop onprem aws1

    #  At this point we have only operated on the gslbState.desired.yaml file.  
    #  At any time we can submit this configuration into F5 CloudServices with the gslb-commit command. 

    # Publish the gslbState.desired.yaml file
    gslb-commit
    
    # If succeeds, at this point the necessary DNS records will be setup and the GSLB’s health monitors will start 
    # probing the routes of the shop namespace in onprem and aws1 deployments.
    
    
    ###################################################
    # We are going to operate with the project/namespace crm. 

    # We retrieve the routes from the onprem deployment 
    project-retrieve crm onprem

    # This time we publish it into GSLB straight away
    gslb-commit

    # Next we populate the aws likewise we did for shop before
    project-populate crm onprem aws

    # We commit the change into GSLB as well, which succeeds. [*]
    gslb-commit
    
    # This time we decide to rollback the change. For which we have to perform the following two actions:
    gslb-rollback
    gslb-commit
    
    # We would have needed to perform only gslb-rollback if the previous publishing [*] would 
    # not have succeeded.
    
    ######################################################
    # At this point the overall state is:
    #
    # shop’s routes are in the onprem and aws deployments.
    # crm’s routes are only in the onprem deployment.
    #
