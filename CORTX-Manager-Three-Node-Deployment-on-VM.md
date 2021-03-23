# Baseline to be made available:
1. CentOS 7.8 VM
2. Consul Version 1.7.8
3. Elasticsearch Version 6.8.8 Open Source

# Pre-Requisites Installation:
## _**Execute each command on all the three nodes**_
# Install Cortx-Management-Portal:
Please follow [CORTX Manager Portal Standalone Deployment on VM : Manual](https://github.com/Seagate/cortx-management-portal/wiki/CORTX-Manager-Portal-Standalone-Deployment-on-VM-:-Manual)
### 1. Installing Elasticsearch
* Java installation is pre-requisite for elasticsearch installation. Check if java is installed: ```java -version``` 
```text
$ yum install -y  java-1.8.0-openjdk
$ java -version
openjdk version "1.8.0_272"
OpenJDK Runtime Environment (build 1.8.0_272-b10)
OpenJDK 64-Bit Server VM (build 25.272-b10, mixed mode)
```
Import the Elasticsearch PGP Key
```
rpm --import https://artifacts.elastic.co/GPG-KEY-elasticsearch
```
Create a file called `elasticsearch.repo` in the `/etc/yum.repos.d/` directory containing:
```
[elasticsearch-6.x]
name=Elasticsearch repository for 6.x packages
baseurl=https://artifacts.elastic.co/packages/6.x/yum
gpgcheck=1
gpgkey=https://artifacts.elastic.co/GPG-KEY-elasticsearch
enabled=1
autorefresh=1
type=rpm-md
```
Install Elasticsearch
```
sudo yum install elasticsearch
```
Enable and Start Elasticsearch service
```
systemctl enable elasticsearch.service
systemctl start elasticsearch.service
```
Please refer the following [installation guide](https://www.elastic.co/guide/en/elasticsearch/reference/6.8/rpm.html).

### 2. Installing Consul
```text
yum-config-manager --add-repo https://rpm.releases.hashicorp.com/RHEL/hashicorp.repo
```
Install using yum command.
```text
yum -y install consul-1.7.8 --nogpgcheck
```
Edit `/usr/lib/systemd/system/consul.service` file and add ` -bind=127.0.0.1 -server -bootstrap-expect=1 ` flags.
consul.service will look like:
```
[Unit]
Description="HashiCorp Consul - A service mesh solution"
Documentation=https://www.consul.io/
Requires=network-online.target
After=network-online.target
ConditionFileNotEmpty=/etc/consul.d/consul.hcl

[Service]
User=consul
Group=consul
ExecStart=/usr/bin/consul agent -config-dir=/etc/consul.d/ -bind=127.0.0.1 -server -bootstrap-expect=1
ExecReload=/usr/bin/consul reload
ExecStop=/usr/bin/consul leave
KillMode=process
Restart=on-failure
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
```
Reload daemon, and restart consul service
```
systemctl daemon-reload
systemctl restart consul.service
```
3. Install `cortx-py-utils`, `python36-cortx-prvsnr` using yum command. Example:
```
yum install -y http://cortx-storage.colo.seagate.com/releases/cortx/github/integration-custom-ci/centos-7.8.2003/custom-build-836/cortx_iso/cortx-py-utils-2.0.0-184_6e0ae69.noarch.rpm
```
```
yum install -y http://cortx-storage.colo.seagate.com/releases/cortx/github/integration-custom-ci/centos-7.8.2003/custom-build-836/cortx_iso/python36-cortx-prvsnr-2.0.43-836_git3b11fbac.x86_64.rpm
```

# Install Cortx-Manager:
1. Install Cortx-manager and Cortx-cli RPM using the Following Command:
```text
$ sudo rpm -i http://cortx-storage.colo.seagate.com/releases/cortx/components/github/main/centos-7.8.2003/dev/csm-agent/72/cortx-cli-1.0.0-72_69e9d598.x86_64.rpm
$ sudo rpm -i http://cortx-storage.colo.seagate.com/releases/cortx/components/github/main/centos-7.8.2003/dev/csm-agent/72/cortx-csm_agent-1.0.0-72_69e9d598.x86_64.rpm
```
2. Fetch Machine Id from each node using Following Command:
```text
$ cat /etc/machine-id
``` 
e.g:
```text
# cat /etc/machine-id
6b819f883aeeda321a3f66615bcca5c0
```
3. Create configuration templates for each one of the phase from post_install, prepare, config, init.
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
| TMPL_CLUSTER_ID | c180aef3cc6420ce68eded0efc1480aef3cc64200e8 | CLuster Id |

<br />
Following table shows the template structure with sample template

| Phase | Template | Template with Sample values |
| --------------- | --------------- | --------------- |
| post_install |  {"DEPLOYMENT":{"mode":"dev"},"cortx":{"software":{"csm":{"user":"csm"}}},"server_node":{"TMPL_MACHINE_ID-1":{"type":"VM","storage":{"enclosure_id":"enclosure_id"}},"TMPL_MACHINE_ID-2":{"type":"VM","storage":{"enclosure_id":"enclosure_id"}},"TMPL_MACHINE_ID-3":{"type":"VM","storage":{"enclosure_id":"enclosure_id"}}},"storage_enclosure":{"enclosure_id":{"type":"other"}}} | {"DEPLOYMENT":{"mode":"dev"},"cortx":{"software":{"csm":{"user":"csm"}}},"server_node":{"bdf68ed0efc148ce8d20c580aef3cc64":{"type":"VM","storage":{"enclosure_id":"enclosure_id"}},"c148ce8d580ad0efef3cc6bdf68e420c":{"type":"VM","storage":{"enclosure_id":"enclosure_id"}},"80aef3cc6420cbdf68ed0efc148ce8d5":{"type":"VM","storage":{"enclosure_id":"enclosure_id"}}},"storage_enclosure":{"enclosure_id":{"type":"other"}}} |
| prepare | {"DEPLOYMENT":{"mode":"dev"},"cortx":{"software":{"csm":{"user":"csm","secret":"csm"},"openldap":{"sgiam":{"user":"sgiamadmin","secret":"ldapadmin"}}}},"server_node":{"TMPL_MACHINE_ID-1":{"type":"VM","name":"TMPL_SERVER_NAME-1","hostname":"TMPL_SERVER_HOSTNAME-1","cluster_id":"cluster_id","storage":{"enclosure_id":"enclosure_id"},"network":{"data":{"roaming_ip":"127.0.0.1","public_fqdn":"localhost"}}},"TMPL_MACHINE_ID-2":{"type":"VM","name":"TMPL_SERVER_NAME-2","hostname":"TMPL_SERVER_HOSTNAME-2","cluster_id":"cluster_id","storage":{"enclosure_id":"enclosure_id"},"network":{"data":{"roaming_ip":"127.0.0.1","public_fqdn":"localhost"}}},"TMPL_MACHINE_ID-3":{"type":"VM","name":"TMPL_SERVER_NAME-3","hostname":"TMPL_SERVER_HOSTNAME-3","cluster_id":"cluster_id","storage":{"enclosure_id":"enclosure_id"},"network":{"data":{"roaming_ip":"127.0.0.1","public_fqdn":"localhost"}}}},"storage_enclosure":{"enclosure_id":{"type":"other"}}} | {"DEPLOYMENT":{"mode":"dev"},"cortx":{"software":{"csm":{"user":"cortxub","secret":"cortxub"},"openldap":{"sgiam":{"user":"sgiamadmin","secret":"ldapadmin"}}}},"server_node":{"bdf68ed0efc148ce8d20c580aef3cc64":{"type":"VM","name":"srvnode-1","hostname":"ssc-vm-2623.colo.seagate.com","cluster_id":"cluster_id","storage":{"enclosure_id":"enclosure_id"},"network":{"data":{"roaming_ip":"127.0.0.1","public_fqdn":"localhost"}}},"c148ce8d580ad0efef3cc6bdf68e420c":{"type":"VM","name":"srvnode-2","hostname":"ssc-vm-2624.colo.seagate.com","cluster_id":"cluster_id","storage":{"enclosure_id":"enclosure_id"},"network":{"data":{"roaming_ip":"127.0.0.1","public_fqdn":"localhost"}}},"80aef3cc6420cbdf68ed0efc148ce8d5":{"type":"VM","name":"srvnode-3","hostname":"ssc-vm-2625.colo.seagate.com","cluster_id":"cluster_id","storage":{"enclosure_id":"enclosure_id"},"network":{"data":{"roaming_ip":"127.0.0.1","public_fqdn":"localhost"}}}},"storage_enclosure":{"enclosure_id":{"type":"other"}}} |
| config | {"DEPLOYMENT":{"mode":"dev"},"cortx":{"software":{"csm":{"user":"csm","secret":"csm"},"openldap":{"sgiam":{"user":"sgiamadmin","secret":"ldapadmin"}}}},"server_node":{"TMPL_MACHINE_ID-1":{"type":"VM","name":"TMPL_SERVER_NAME-1","hostname":"TMPL_SERVER_HOSTNAME-1","cluster_id":"cluster_id","storage":{"enclosure_id":"enclosure_id"},"network":{"data":{"roaming_ip":"127.0.0.1","public_fqdn":"localhost"}}},"TMPL_MACHINE_ID-2":{"type":"VM","name":"TMPL_SERVER_NAME-2","hostname":"TMPL_SERVER_HOSTNAME-2","cluster_id":"cluster_id","storage":{"enclosure_id":"enclosure_id"},"network":{"data":{"roaming_ip":"127.0.0.1","public_fqdn":"localhost"}}},"TMPL_MACHINE_ID-3":{"type":"VM","name":"TMPL_SERVER_NAME-3","hostname":"TMPL_SERVER_HOSTNAME-3","cluster_id":"cluster_id","storage":{"enclosure_id":"enclosure_id"},"network":{"data":{"roaming_ip":"127.0.0.1","public_fqdn":"localhost"}}}},"storage_enclosure":{"enclosure_id":{"type":"other"}},"cluster":{"cluster_id":{"network":{"management":{"virtual_host":"127.0.0.1"}}}}} | {"DEPLOYMENT":{"mode":"dev"},"cortx":{"software":{"csm":{"user":"csm","secret":"csm"},"openldap":{"sgiam":{"user":"sgiamadmin","secret":"ldapadmin"}}}},"server_node":{"bdf68ed0efc148ce8d20c580aef3cc64":{"type":"VM","name":"srvnode-1","hostname":"ssc-vm-2625.colo.seagate.com","cluster_id":"cluster_id","storage":{"enclosure_id":"enclosure_id"},"network":{"data":{"roaming_ip":"127.0.0.1","public_fqdn":"localhost"}}},"c148ce8d580ad0efef3cc6bdf68e420c":{"type":"VM","name":"srvnode-2","hostname":"ssc-vm-2625.colo.seagate.com","cluster_id":"cluster_id","storage":{"enclosure_id":"enclosure_id"},"network":{"data":{"roaming_ip":"127.0.0.1","public_fqdn":"localhost"}}},"80aef3cc6420cbdf68ed0efc148ce8d5":{"type":"VM","name":"srvnode-3","hostname":"ssc-vm-2625.colo.seagate.com","cluster_id":"cluster_id","storage":{"enclosure_id":"enclosure_id"},"network":{"data":{"roaming_ip":"127.0.0.1","public_fqdn":"localhost"}}}},"storage_enclosure":{"enclosure_id":{"type":"other"}},"cluster":{"cluster_id":{"network":{"management":{"virtual_host":"127.0.0.1"}}}}} |
| init | {"DEPLOYMENT":{"mode":"dev"},"cortx":{"software":{"csm":{"user":"csm","secret":"csm"},"openldap":{"sgiam":{"user":"sgiamadmin","secret":"ldapadmin"}}}},"server_node":{"TMPL_MACHINE_ID-1":{"type":"VM","name":"TMPL_SERVER_NAME-1","hostname":"TMPL_SERVER_HOSTNAME-1","cluster_id":"cluster_id","storage":{"enclosure_id":"enclosure_id"},"network":{"data":{"roaming_ip":"127.0.0.1","public_fqdn":"localhost"}}},"TMPL_MACHINE_ID-2":{"type":"VM","name":"TMPL_SERVER_NAME-2","hostname":"TMPL_SERVER_HOSTNAME-2","cluster_id":"cluster_id","storage":{"enclosure_id":"enclosure_id"},"network":{"data":{"roaming_ip":"127.0.0.1","public_fqdn":"localhost"}}},"TMPL_MACHINE_ID-3":{"type":"VM","name":"TMPL_SERVER_NAME-3","hostname":"TMPL_SERVER_HOSTNAME-3","cluster_id":"cluster_id","storage":{"enclosure_id":"enclosure_id"},"network":{"data":{"roaming_ip":"127.0.0.1","public_fqdn":"localhost"}}}},"storage_enclosure":{"enclosure_id":{"type":"other"}},"cluster":{"cluster_id":{"network":{"management":{"virtual_host":"127.0.0.1"}}}}} | {"DEPLOYMENT":{"mode":"dev"},"cortx":{"software":{"csm":{"user":"csm","secret":"csm"},"openldap":{"sgiam":{"user":"sgiamadmin","secret":"ldapadmin"}}}},"server_node":{"bdf68ed0efc148ce8d20c580aef3cc64":{"type":"VM","name":"srvnode-1","hostname":"ssc-vm-2625.colo.seagate.com","cluster_id":"cluster_id","storage":{"enclosure_id":"enclosure_id"},"network":{"data":{"roaming_ip":"127.0.0.1","public_fqdn":"localhost"}}},"c148ce8d580ad0efef3cc6bdf68e420c":{"type":"VM","name":"srvnode-2","hostname":"ssc-vm-2625.colo.seagate.com","cluster_id":"cluster_id","storage":{"enclosure_id":"enclosure_id"},"network":{"data":{"roaming_ip":"127.0.0.1","public_fqdn":"localhost"}}},"80aef3cc6420cbdf68ed0efc148ce8d5":{"type":"VM","name":"srvnode-3","hostname":"ssc-vm-2625.colo.seagate.com","cluster_id":"cluster_id","storage":{"enclosure_id":"enclosure_id"},"network":{"data":{"roaming_ip":"127.0.0.1","public_fqdn":"localhost"}}}},"storage_enclosure":{"enclosure_id":{"type":"other"}},"cluster":{"cluster_id":{"network":{"management":{"virtual_host":"127.0.0.1"}}}}} |

# Cortx-manager mini Provisioning.
Execute py-utils mini provisioing commands along with cortx-manager mini provisiioning commands.

1. Post Install
```text
$ utils_setup post_install  --config json:/<your_json_file_path>
$ csm_setup post_install --config json:/<your_json_file_path>
```
e.g
```text
$ utils_setup post_install --config json:///tmp/cortx-config/utils.post_install.tmpl.3-node
:PASS

$ csm_setup post_install --config json:///opt/seagate/cortx/csm/conf/csm.post_install.tmpl.3-node
:PASS
```
2. Prepare
```text
$ utils_setup prepare  --config json:/<your_json_file_path>
$ csm_setup prepare --config json:/<your_json_file_path>
```
e.g
```text
$ utils_setup prepare --config json:///tmp/cortx-config/utils.prepare.tmpl.3-node
:PASS

$ csm_setup prepare --config json:///opt/seagate/cortx/csm/conf/csm.prepare.tmpl.3-node
:PASS
```
3. Config
```text
$ utils_setup config --config json:/<your_json_file_path>
$ csm_setup config --config json:/<your_json_file_path>
```
e.g
```text
$ utils_setup config --config json:///tmp/cortx-config/utils.init.tmpl.3-node
:PASS

$ csm_setup config --config json:///opt/seagate/cortx/csm/conf/csm.init.tmpl.3-node
:PASS
```

4. Init
```text
$ utils_setup init --config json:/<your_json_file_path>
$ csm_setup init --config json:/<your_json_file_path>
```
e.g
```text
$ utils_setup init --config json:///tmp/cortx-config/utils.init.tmpl.3-node
:PASS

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
[root@VM ~]# sudo csm_setup test -t /opt/seagate/cortx/csm/test/plans/self_test.pln -f /opt/seagate/cortx/csm/test/test_data/args.yaml -l /tmp/csm_test -o /tmp/test.out
:PASS
```
