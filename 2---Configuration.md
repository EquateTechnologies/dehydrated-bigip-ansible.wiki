## Dehydrated BIG-IP Ansible Configuration

Two configuration files need to be modified to configure things.

1. An Ansible inventory file describing BIG-IP systems and how to connect to them, optionally encrypted using Ansible Vault
2. A dehydrated conf.d file, e.g. the default conf.d/local.sh file, which should contain environment variables used by the hook scripts

```
Example Ansible inventory
```

```
Example conf.d file content
```
