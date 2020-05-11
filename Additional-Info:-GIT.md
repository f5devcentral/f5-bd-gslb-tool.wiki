GIT can be used as source of truth. To use git an additional steps need to be done at setup time. No additional commands need to be used afterwards since the required git commands to update the source of truth are embedded in the **gslb-** commands.

The following configuration files are stored in the source of truth:

* **vars/gslbState.current.yaml** --> the last published/committed state in F5 Cloud Services.
* **vars/gslbState.desired.yaml** --> the yet to be published/committed state in F5 Cloud Services. This is file is the working file of the *project-* commands. 
* **vars/gslbState.log** --> A human readable log file of all **gslb-** commands.
* **vars/setup.yaml** --> The configuration of gslb-tool.

Note: credentials are not stored in the GIT repository.

# If you need to setup the GIT repository first time

# If the GIT repository has been already setup

