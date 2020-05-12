# Overview

GIT can be used as source of truth. gslb-tool automatically checks if git is in use by checking the existence of a vars/.git directory.

To use git only an initial git repository configuration has to be done once. The **gslb-** commands automatically will issue the required git commands automatically.

The following configuration files are stored in the source of truth:

* **vars/gslbState.current.yaml** --> the last published/committed state in F5 Cloud Services.
* **vars/gslbState.desired.yaml** --> the yet to be published/committed state in F5 Cloud Services. This is file is the working file of the **project-** commands. 
* **vars/gslbState.log** --> A human readable log file of all **gslb-** commands.
* **vars/setup.yaml** --> The main configuration file of gslb-tool.
* **vars/setup.gslb-tool-verify.yaml** --> A configuration file specific to the gslb-tool-verify command.

Note: credentials are not stored in the GIT repository.

# If you need to setup the GIT repository first time

This differs depending on the git server you are using. The next instructions are for a regular git/ssh server:

* In the git server:

1. Change to the directory where the repositories are located.

2. Create a folder and initialize it in the GIT server, it is suggested to use the BASE_DOMAIN, in this example we will use f5bddemos.io:

```
    mkdir f5bddemos.io.git
    cd f5bddemos.io.git
    git init --bare
```

* In the host where gslb-tool is going to be run:

1. Create initial files for the repository (skip this if you have already setup gslb-tool).

```
cp vars.init/* vars
```
2. Change to the **vars** directory inside the base directory of the tool.

3. Perform the initial commit.

```
git init
git add *.yaml *.log
git commit -m 'Initial commit with an not validated config'
git remote add origin git@git-server:f5bddemos.io.git
git push origin master
```
4. Every time that you update the `setup.yaml`, `credentials.yaml` or `setup.gslb-tool-verify.yaml` files

Verify the configuration is valid with `gslb-tool-verify` and then commit the updated configuration by running the `gslb-tool-setup-update` command.

# If the GIT repository has been already setup and contains a valid configuration.

Following the example above, just run the next command from gslb-tool's base config:

    git clone user@git-server:f5bddemos.io.git vars

Verify the configuration is valid with the `gslb-tool-verify` command. 

If later on you update the configuration besides validating it with `gslb-tool-verify` you will have to commit the updated configuration by running the `gslb-tool-setup-update` command.

# Additional information

More detailed instructions can be found in the next link [https://git-scm.com/book/en/v2/Git-on-the-Server-Setting-Up-the-Server](https://git-scm.com/book/en/v2/Git-on-the-Server-Setting-Up-the-Server).

