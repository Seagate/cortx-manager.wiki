# Baseline to be made available:
1. CentOS 7.8 VM

# Pre-Requisites Installation:
## _**Execute each command on all the three nodes**_

1. Install pre-requisite:
```text
curl -s http://cortx-storage.colo.seagate.com/releases/cortx/third-party-deps/rpm/install-cortx-prereq.sh | bash
```
2. Follow and execute steps mention in cortx-py-utils wiki page
[Cortx-py-utils mini provisioning ](https://github.com/Seagate/cortx-utils/wiki/cortx-py-utils-multi-node-provisioning:-Manual)

3. Fetch Machine Id from each node using Following Command:
```text
$ cat /etc/machine-id
``` 
e.g:
```text
# cat /etc/machine-id
6b819f883aeeda321a3f66615bcca5c0
```
4. Create configuration templates for each one of the phase from post_install, prepare, config, init.
<br />
 
Following is template feilds to be replaced with actual values across all the configuration templates

| Template Feilds | Sample Values for feild | Description |
| --------------- | --------------- | --------------- |
| TMPL_MACHINE_ID-1 | bdf68ed0efc148ce8d580aef3cc6420c | Machine-id of server-node-1 <br /> Obtained by command `cat /etc/machine-id`|
| TMPL_MACHINE_ID-2 | 68ed0efc148ce8d580aef3cc6420cbdf | Machine-id of server-node-2 <br /> Obtained by command `cat /etc/machine-id`|
| TMPL_MACHINE_ID-3 | 8ed0efc148bdf6ce8d580aef3cc6420c | Machine-id of server-node-3 <br /> Obtained by command `cat /etc/machine-id`|
| TMPL_SERVER_NAME-1 | srvnode-1 | Server name of node-1 |
| TMPL_SERVER_NAME-2 | srvnode-1 | Server name of node-2 |
| TMPL_SERVER_NAME-3 | srvnode-1 | Server name of node-3 |
| TMPL_SERVER_HOSTNAME-1 | ssc-vm-2621.colo.seagate.com | Hostname of node-1 |
| TMPL_SERVER_HOSTNAME-2 | ssc-vm-2622.colo.seagate.com | Hostname of node-2 |
| TMPL_SERVER_HOSTNAME-3 | ssc-vm-2623.colo.seagate.com | Hostname of node-3 |
| TMPL_CLUSTER_ID | bae4b468-565d-49df-9495-a43a5d89babc | UUID |

<br />
Following table shows the template structure with sample template

| Phase | Template | Template with Sample values |
| --------------- | --------------- | --------------- |
| post_install |  {"DEPLOYMENT":{"mode":"dev"},"cortx":{"software":{"csm":{"user":"csm"}}},"server_node":{"TMPL_MACHINE_ID-1":{"type":"VM","storage":{"enclosure_id":"enclosure_id"}},"TMPL_MACHINE_ID-2":{"type":"VM","storage":{"enclosure_id":"enclosure_id"}},"TMPL_MACHINE_ID-3":{"type":"VM","storage":{"enclosure_id":"enclosure_id"}}},"storage_enclosure":{"enclosure_id":{"type":"other"}}} | {"DEPLOYMENT":{"mode":"dev"},"cortx":{"software":{"csm":{"user":"csm"}}},"server_node":{"bdf68ed0efc148ce8d20c580aef3cc64":{"type":"VM","storage":{"enclosure_id":"enclosure_id"}},"c148ce8d580ad0efef3cc6bdf68e420c":{"type":"VM","storage":{"enclosure_id":"enclosure_id"}},"80aef3cc6420cbdf68ed0efc148ce8d5":{"type":"VM","storage":{"enclosure_id":"enclosure_id"}}},"storage_enclosure":{"enclosure_id":{"type":"other"}}} |
| prepare | {"DEPLOYMENT":{"mode":"dev"},"cortx":{"software":{"csm":{"user":"csm","secret":"csm"},"openldap":{"sgiam":{"user":"sgiamadmin","secret":"ldapadmin"}}}},"server_node":{"TMPL_MACHINE_ID-1":{"type":"VM","name":"TMPL_SERVER_NAME-1","hostname":"TMPL_SERVER_HOSTNAME-1","cluster_id":"TMPL_CLUSTER_ID","storage":{"enclosure_id":"enclosure_id"},"network":{"data":{"roaming_ip":"127.0.0.1","public_fqdn":"localhost"}}},"TMPL_MACHINE_ID-2":{"type":"VM","name":"TMPL_SERVER_NAME-2","hostname":"TMPL_SERVER_HOSTNAME-2","cluster_id":"TMPL_CLUSTER_ID","storage":{"enclosure_id":"enclosure_id"},"network":{"data":{"roaming_ip":"127.0.0.1","public_fqdn":"localhost"}}},"TMPL_MACHINE_ID-3":{"type":"VM","name":"TMPL_SERVER_NAME-3","hostname":"TMPL_SERVER_HOSTNAME-3","cluster_id":"TMPL_CLUSTER_ID","storage":{"enclosure_id":"enclosure_id"},"network":{"data":{"roaming_ip":"127.0.0.1","public_fqdn":"localhost"}}}},"storage_enclosure":{"enclosure_id":{"type":"other"}}} | {"DEPLOYMENT":{"mode":"dev"},"cortx":{"software":{"csm":{"user":"cortxub","secret":"cortxub"},"openldap":{"sgiam":{"user":"sgiamadmin","secret":"ldapadmin"}}}},"server_node":{"bdf68ed0efc148ce8d20c580aef3cc64":{"type":"VM","name":"srvnode-1","hostname":"ssc-vm-2623.colo.seagate.com","cluster_id":"bae4b468-565d-49df-9495-a43a5d89babc","storage":{"enclosure_id":"enclosure_id"},"network":{"data":{"roaming_ip":"127.0.0.1","public_fqdn":"localhost"}}},"c148ce8d580ad0efef3cc6bdf68e420c":{"type":"VM","name":"srvnode-2","hostname":"ssc-vm-2624.colo.seagate.com","cluster_id":"bae4b468-565d-49df-9495-a43a5d89babc","storage":{"enclosure_id":"enclosure_id"},"network":{"data":{"roaming_ip":"127.0.0.1","public_fqdn":"localhost"}}},"80aef3cc6420cbdf68ed0efc148ce8d5":{"type":"VM","name":"srvnode-3","hostname":"ssc-vm-2625.colo.seagate.com","cluster_id":"bae4b468-565d-49df-9495-a43a5d89babc","storage":{"enclosure_id":"enclosure_id"},"network":{"data":{"roaming_ip":"127.0.0.1","public_fqdn":"localhost"}}}},"storage_enclosure":{"enclosure_id":{"type":"other"}}} |
| config | {"DEPLOYMENT":{"mode":"dev"},"cortx":{"software":{"csm":{"user":"csm","secret":"csm"},"openldap":{"sgiam":{"user":"sgiamadmin","secret":"ldapadmin"}}}},"server_node":{"TMPL_MACHINE_ID-1":{"type":"VM","name":"TMPL_SERVER_NAME-1","hostname":"TMPL_SERVER_HOSTNAME-1","cluster_id":"TMPL_CLUSTER_ID","storage":{"enclosure_id":"enclosure_id"},"network":{"data":{"roaming_ip":"127.0.0.1","public_fqdn":"localhost"}}},"TMPL_MACHINE_ID-2":{"type":"VM","name":"TMPL_SERVER_NAME-2","hostname":"TMPL_SERVER_HOSTNAME-2","cluster_id":"TMPL_CLUSTER_ID","storage":{"enclosure_id":"enclosure_id"},"network":{"data":{"roaming_ip":"127.0.0.1","public_fqdn":"localhost"}}},"TMPL_MACHINE_ID-3":{"type":"VM","name":"TMPL_SERVER_NAME-3","hostname":"TMPL_SERVER_HOSTNAME-3","cluster_id":"TMPL_CLUSTER_ID","storage":{"enclosure_id":"enclosure_id"},"network":{"data":{"roaming_ip":"127.0.0.1","public_fqdn":"localhost"}}}},"storage_enclosure":{"enclosure_id":{"type":"other"}},"cluster":{"cluster_id":{"network":{"management":{"virtual_host":"127.0.0.1"}}}}} | {"DEPLOYMENT":{"mode":"dev"},"cortx":{"software":{"csm":{"user":"csm","secret":"csm"},"openldap":{"sgiam":{"user":"sgiamadmin","secret":"ldapadmin"}}}},"server_node":{"bdf68ed0efc148ce8d20c580aef3cc64":{"type":"VM","name":"srvnode-1","hostname":"ssc-vm-2625.colo.seagate.com","cluster_id":"bae4b468-565d-49df-9495-a43a5d89babc","storage":{"enclosure_id":"enclosure_id"},"network":{"data":{"roaming_ip":"127.0.0.1","public_fqdn":"localhost"}}},"c148ce8d580ad0efef3cc6bdf68e420c":{"type":"VM","name":"srvnode-2","hostname":"ssc-vm-2625.colo.seagate.com","cluster_id":"bae4b468-565d-49df-9495-a43a5d89babc","storage":{"enclosure_id":"enclosure_id"},"network":{"data":{"roaming_ip":"127.0.0.1","public_fqdn":"localhost"}}},"80aef3cc6420cbdf68ed0efc148ce8d5":{"type":"VM","name":"srvnode-3","hostname":"ssc-vm-2625.colo.seagate.com","cluster_id":"bae4b468-565d-49df-9495-a43a5d89babc","storage":{"enclosure_id":"enclosure_id"},"network":{"data":{"roaming_ip":"127.0.0.1","public_fqdn":"localhost"}}}},"storage_enclosure":{"enclosure_id":{"type":"other"}},"cluster":{"cluster_id":{"network":{"management":{"virtual_host":"127.0.0.1"}}}}} |
| init | {"DEPLOYMENT":{"mode":"dev"},"cortx":{"software":{"csm":{"user":"csm","secret":"csm"},"openldap":{"sgiam":{"user":"sgiamadmin","secret":"ldapadmin"}}}},"server_node":{"TMPL_MACHINE_ID-1":{"type":"VM","name":"TMPL_SERVER_NAME-1","hostname":"TMPL_SERVER_HOSTNAME-1","cluster_id":"TMPL_CLUSTER_ID","storage":{"enclosure_id":"enclosure_id"},"network":{"data":{"roaming_ip":"127.0.0.1","public_fqdn":"localhost"}}},"TMPL_MACHINE_ID-2":{"type":"VM","name":"TMPL_SERVER_NAME-2","hostname":"TMPL_SERVER_HOSTNAME-2","cluster_id":"TMPL_CLUSTER_ID","storage":{"enclosure_id":"enclosure_id"},"network":{"data":{"roaming_ip":"127.0.0.1","public_fqdn":"localhost"}}},"TMPL_MACHINE_ID-3":{"type":"VM","name":"TMPL_SERVER_NAME-3","hostname":"TMPL_SERVER_HOSTNAME-3","cluster_id":"TMPL_CLUSTER_ID","storage":{"enclosure_id":"enclosure_id"},"network":{"data":{"roaming_ip":"127.0.0.1","public_fqdn":"localhost"}}}},"storage_enclosure":{"enclosure_id":{"type":"other"}},"cluster":{"cluster_id":{"network":{"management":{"virtual_host":"127.0.0.1"}}}}} | {"DEPLOYMENT":{"mode":"dev"},"cortx":{"software":{"csm":{"user":"csm","secret":"csm"},"openldap":{"sgiam":{"user":"sgiamadmin","secret":"ldapadmin"}}}},"server_node":{"bdf68ed0efc148ce8d20c580aef3cc64":{"type":"VM","name":"srvnode-1","hostname":"ssc-vm-2625.colo.seagate.com","cluster_id":"bae4b468-565d-49df-9495-a43a5d89babc","storage":{"enclosure_id":"enclosure_id"},"network":{"data":{"roaming_ip":"127.0.0.1","public_fqdn":"localhost"}}},"c148ce8d580ad0efef3cc6bdf68e420c":{"type":"VM","name":"srvnode-2","hostname":"ssc-vm-2625.colo.seagate.com","cluster_id":"bae4b468-565d-49df-9495-a43a5d89babc","storage":{"enclosure_id":"enclosure_id"},"network":{"data":{"roaming_ip":"127.0.0.1","public_fqdn":"localhost"}}},"80aef3cc6420cbdf68ed0efc148ce8d5":{"type":"VM","name":"srvnode-3","hostname":"ssc-vm-2625.colo.seagate.com","cluster_id":"bae4b468-565d-49df-9495-a43a5d89babc","storage":{"enclosure_id":"enclosure_id"},"network":{"data":{"roaming_ip":"127.0.0.1","public_fqdn":"localhost"}}}},"storage_enclosure":{"enclosure_id":{"type":"other"}},"cluster":{"cluster_id":{"network":{"management":{"virtual_host":"127.0.0.1"}}}}} |

# Cortx-manager mini Provisioning.
Execute cortx-py-utils mini provisioning commands along with cortx-manager mini provisioning commands as given below.

1. Post Install
```text
$ /opt/seagate/cortx/utils/bin/utils_setup post_install  --config json:/<your_json_file_path>
$ csm_setup post_install --config json:/<your_json_file_path>
```
e.g
```text
$ /opt/seagate/cortx/utils/bin/utils_setup post_install --config json:///tmp/cortx-config/utils.post_install.tmpl.3-node
:PASS

$ csm_setup post_install --config json:///opt/seagate/cortx/csm/conf/csm.post_install.tmpl.3-node
:PASS
```
2. Prepare
```text
$ csm_setup prepare --config json:/<your_json_file_path>
```
e.g
```text
$ csm_setup prepare --config json:///opt/seagate/cortx/csm/conf/csm.prepare.tmpl.3-node
:PASS
```
3. Config
```text
$ /opt/seagate/cortx/utils/bin/utils_setup config --config json:/<your_json_file_path>
$ csm_setup config --config json:/<your_json_file_path>
```
e.g
```text
$ /opt/seagate/cortx/utils/bin/utils_setup config --config json:///tmp/cortx-config/utils.init.tmpl.3-node
:PASS

$ csm_setup config --config json:///opt/seagate/cortx/csm/conf/csm.init.tmpl.3-node
:PASS
```

4. Init
```text
$ csm_setup init --config json:/<your_json_file_path>
```
e.g
```text
$ csm_setup init --config json:///opt/seagate/cortx/csm/conf/csm.init.tmpl.3-node
:PASS
```


# Start CORTX manager

1. Run Cortx-Manager using the Following Command:

```Text
[root@VM ~]# systemctl start csm_agent
```
# Running Test for CSM

1. CSM test in mini-provisioner can be executed via csm setup command as:
```text
$ csm_setup test
```
Help Section of the Following Command is Given below as follows.

```text
$ csm_setup test -h
usage: csm_setup test [-h] [-t T] [-f F] [-l L] [-o O]

optional arguments:
  -h, --help  show this help message and exit
  -t T        Plan File Name that needs to be Executed.
  -f F        Path of args.yaml.
  -l L        Path for log file.
  -o O        Print final result in file return fail if any one of test failed.

```
e.g
```text
[root@VM ~]# csm_setup test -t /opt/seagate/cortx/csm/test/plans/self_test.pln -f /opt/seagate/cortx/csm/test/test_data/args.yaml -l /tmp/csm_test -o /tmp/test.out
:PASS
```
