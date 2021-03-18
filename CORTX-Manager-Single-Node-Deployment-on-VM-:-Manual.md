# Baseline to be made available:
1. CentOS 7.8 VM
2. Consul Version 1.7.8
3. Elasticsearch Version 6.8.8 Open Source

# Pre-Requisites Installation:
1. Installing Elasticsearch: 

Please refer the following [installation guide](https://www.elastic.co/guide/en/elasticsearch/reference/6.8/rpm.html).

2. Installing Consul:
```text
yum-config-manager --add-repo https://rpm.releases.hashicorp.com/RHEL/hashicorp.repo
```
Install using yum command.
```text
yum -y install consul-1.7.8 --nogpgcheck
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
2. Fetch Your Machine Id using Following Command:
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
  "cluster": {
    "cluster_id": "bae4b468-565d-49df-9495-a43a5d89babc",
    "DEPLOYMENT": {
      "mode": "DEV"
    },
    "server_nodes": {
      "machine_id": "srvnode-1"
    },
    "srvnode-1": {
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
4. In above JSON replace "machine_id" with the one of your system :from step number 2. So the final output should be something like.
```Json
{
  "cluster": {
    "cluster_id": "bae4b468-565d-49df-9495-a43a5d89babc",
    "DEPLOYMENT": {
      "mode": "DEV"
    },
    "server_nodes": {
      "6b819f883aeeda321a3f66615bcca5c0": "srvnode-1"
    },
    "srvnode-1": {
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
