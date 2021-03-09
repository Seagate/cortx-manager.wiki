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
3. Create a JSON configuration file, which will act as py-utils:confstore back-end.
Example Config:
```Json
{
  "DEPLOYMENT": {
      "mode": "DEV"
    },
  "cluster": {
    "cluster_id": "bae4b468-565d-49df-9495-a43a5d89babc",
    "server_nodes": {
      "machine_id1": "srvnode-1",
      "machine_id2": "srvnode-2",
      "machine_id3": "srvnode-3"
    },
    "srvnode-1": {
      "node_type": "VM"
    },
    "srvnode-2": {
      "node_type": "VM"
    },
    "srvnode-3": {
      "node_type": "VM"
    }

  },
  "system": {
    "service-user": {
      "name": "csm",
      "secret": "csm"
    }
  },
  "storage": {
    "type": "virtual"
  }
}
```
### OR

Open the File Present at location 
```
/opt/seagate/cortx/csm/templates/csm_setup_conf_template.json
```
4. In above JSON replace "machine_id1","machine_id2","machine_id3" with the one obtain from above command which is executed on each node. So the final output should be something like.
```Json
{
  "cluster": {
    "cluster_id": "bae4b468-565d-49df-9495-a43a5d89babc",
    "DEPLOYMENT": {
      "mode": "DEV"
    },
    "server_nodes": {
      "6b819f883aef66615eda321a03bcca5c": "srvnode-1",
      "73615bcca5c06f883ab819eeda321a3f": "srvnode-2",
      "3f66615bcca5c06b819f883aeeda321a": "srvnode-3",

    },
    "srvnode-1": {
      "node_type": "VM"
    },
    "srvnode-2": {
      "node_type": "VM"
    },
    "srvnode-3": {
      "node_type": "VM"
    }
  },
  "service": {
    "cortx": {
      "user": "csm",
      "secret": "csm"
    }
  },
  "storage": {
    "type": "virtual"
  }
}
```

# Cortx-manager mini Provisioning.

1. Post Install
```text
$ sudo csm_setup post_install --config json:/<your_json_file_path>
```
e.g
```text
[root@VM ~]# csm_setup post_install  --config json:///opt/seagate/cortx/csm/templates/csm_setup_conf_template.json
:PASS
```
2. Config
```text
$ sudo csm_setup config --config json:/<your_json_file_path>
```
e.g
```text
[root@VM ~]# csm_setup config --config json:///opt/seagate/cortx/csm/templates/csm_setup_conf_template.json
:PASS
```
3. Init
```text
$ sudo csm_setup init --config json:/<your_json_file_path>
```
e.g
```text
[root@VM ~]# csm_setup init --config json:///opt/seagate/cortx/csm/templates/csm_setup_conf_template.json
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
