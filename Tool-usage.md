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

# COMMANDS DESCRIPTION

## Commands that interact with the Openshift/K8s deployments. 

All these commands have the prefix project-* In their names.

Note that none of the commands modify the deployments. These commands retrieve information from the Openshift/K8s deployments and manipulate a locally stored file which contains the desired state of the GSLB configuration.

* **project-retrieve**

This command retrieves all the routes of the given project/namespace and the specified dRouter storing this information in the gslbState.desired.yaml file.

Before retrieving the routes, any previously existing route for that project/namespace in that dRouter stored in the gslbState.desired.yaml file.

By default the retrieved routes will get a GSLB ratio of 100. This can be changed with the project-ratio command.

    Usage: 
      
    project-retrieve <project> <dRouter>

 
* **project-populate**

This command populates (copies) in the gslbState.desired.yaml file the previously retrieved routes of a given project/dRouter (src dRouter) into another dRouter (dest dRouter).

Before populating, all the routes of the given project are deleted from dest dRouter.

Please note that the populated routes into gslbState.desired.yaml might or not exist in the destination dRouter.

Usage considerations. This command useful when we want to copy the routes from a known well-working dRouter, using this source dRouter as reference and copy them into a another (destination) dRouter which might or not be setup properly, having the appropiate routes. The healthchecks will validate the routes in the destination dRouter. With this operation we have the certainty that the new dRouter contains the same routes as the reference (source) dRouter.

    Usage:  
    
    project-populate.sh <project> <source dRouter> <dest dRouter>


* **project-evacuate**

This command the evacuates (removes) from GSLB all the routes being hosted in the given project/namespace and dRouter.

    Usage:
     
    project-evacuate.sh <project> <dRouter>


* **project-ratios**

This command sets the GSLB ratio for each dRouter for a given project/namespace.

Note that it is mandatory to specify ratios for all dRouters defined in gslbState.desired.yaml.

    Usage:
 
    project-ratios <project> '{"dRouter1": "ratio1", "dRouter2": "ratio2", ... }'


## Commands that interact with F5 Cloud Services DNS LB (GSLB).  
 
All these commands have the prefix gslb-* In their names.

* **gslb-commit**

This command pushes the current, locally stored gslbState.desired.yaml into F5 Cloud Services. It publishes the whole content not just the last modifications.

Either it succeeds completely or doesn’t update the GSLB configuration in Cloud Services.


    Usage:

    gslb-commit

    (no parameters required)


* **gslb-rollback**

This command restores the gslbState.desired.yaml file using the file gslbState.current.yaml without commiting this configuration into F5 Cloud Services.
Note that in the case gslbState.desired.yaml has failed, it is not required to commit gslbState.current.yaml given that F5 Cloud Services publishing mechanism operates with an all or nothing paradigm.

    Usage:
    
    gslb-rollback
    
    (no parameters required)


* **gslb-tool-verify**

This command is typically only used at setup time but it can be at any time to verify that the setup Ok.

    Usage:
    
    gslb-tool-verify
    
    (no parameters required)

* **gslb-remove**

This command is a utility useful for testing. It wipes out all the GSLB configuration from F5 Cloud Services.

TODO: implement more granularity and only delete the given GSLB_DOMAIN or (maybe better) recommend to implement a single zone per account.

    Usage:
    
    gslb-remove
    
    (no parameters required)

* **gslb-prepare**

This command is meant to be used for developing the tool. It implements the first steps of gslb-commit: It creates the JSON file that would be uploaded into F5 Cloud Services without actually submitting it.

    Usage:
    
    gslb-prepare
    
    (no parameters required)








