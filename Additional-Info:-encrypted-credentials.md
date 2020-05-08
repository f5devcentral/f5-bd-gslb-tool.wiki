The credentials used by the tool (F5 CloudServices & Openshift clusters) are not stored in the source of truth repository.

Instead the credentials are only locally stored in the vars/credentials.yaml file. This file can be encrypted with **ansible-vault**. 

In order to encrypt the vars/credentials.yaml file use the following command:

`ansible-vault encrypt vars/credentials.yaml`

In order to allow the scripts to use the encrypted credentials export the following environment variable:

`export ANSIBLE_ASK_VAULT_PASS=True`

When using `gslb-tool` in automation tools such as Jenkins it is preferable to use the ansible plugin with the vaultCredentials options.
