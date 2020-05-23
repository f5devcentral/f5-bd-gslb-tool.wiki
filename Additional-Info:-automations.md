Most or all of the scripts with the exception of gslb-tool-verify are a convenience wrapper around a single ansible playbook, for example: the `gslb-commit` mainly just calls the ansible playbook `gslb-commit.yaml`.

When using this tool in automation tools such as Ansible Tower, Spinnaker or Jenkins it might be preferable to do not use the gslb-tool scripts and instead to use the playbooks that are called from the scripts.



