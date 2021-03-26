# Baseline to be made available:
1. CentOS 7.8 VM

# _**Execute each command on all the three nodes**_

# Install Cortx-Management-Portal on each of 3 nodes:

Please refer installation steps mentioned in cortx-mamangment-portal wiki page: [CORTX Manager Portal Standalone Deployment on VM : Manual](https://github.com/Seagate/cortx-management-portal/wiki/CORTX-Manager-Portal-Standalone-Deployment-on-VM-:-Manual)

# Pre-Requisites Installation on each of 3 nodes:

1. Install pre-requisite:
```text
curl -s http://cortx-storage.colo.seagate.com/releases/cortx/third-party-deps/rpm/install-cortx-prereq.sh | bash
```

2. Enable and start `elasticsearch.service`
```
systemctl enable elasticsearch.service
systemctl start elasticsearch.service
```
3. Setup Consul service

* Get IP of each of 3nodes
```
<IP-1>
<IP-2>
<IP-3>
```

* Get Encrypt Key from any one node
  - It will produce key and copy this key as used in configuration.
```
$ consul keygen
zfijcQOtQgpwyP74+cPK4LQ+vwyDTCnIfdZibrnulok=
```

* Update configuration file
    - Update `/etc/consul.d/consul.hcl` file on each node. Add 
```ini
data_dir = "/opt/consul"

client_addr = "0.0.0.0"
bind_addr = "{{ GetInterfaceIP \"eth2\" }}"

ui = true

server = true
bootstrap_expect=3
# Copy encrypt key output from point 2 to below
encrypt = "zfijcQOtQgpwyP74+cPK4LQ+vwyDTCnIfdZibrnulok="
retry_join = ["<IP-1>", "<IP-2>", "<IP-3>"]
```

* Start consul service on all node
```
systemctl status consul
systemctl enable consul
systemctl restart consul
```

* Check consul service
```
consul members

Node      Address    Status   Type   Build  Protocol      DC   Segment
node-1  <IP-1>:8301  alive   server  1.7.8      2         dc1   <all>
node-2  <IP-2>:8301  alive   server  1.7.8      2         dc1   <all>
node-3  <IP-3>:8301  alive   server  1.9.4      2         dc1   <all>
```

4. Install `cortx-py-utils`, `python36-cortx-prvsnr` using yum command. Example:
```
yum install -y http://cortx-storage.colo.seagate.com/releases/cortx/github/integration-custom-ci/centos-7.8.2003/custom-build-896/cortx_iso/cortx-py-utils-2.0.0-195_417dc01.noarch.rpm
```
```
yum install -y http://cortx-storage.colo.seagate.com/releases/cortx/github/integration-custom-ci/centos-7.8.2003/custom-build-896/cortx_iso/python36-cortx-prvsnr-2.0.44-896_git2adc5c76.x86_64.rpm
```

5. Execute following commands to generate config template for utils_setup command:
```
$ conf  json:///tmp/utils_setup.conf.tmpl set -d "=" "cortx>software>common>message_bus_type=kafka"
$ conf  json:///tmp/utils_setup.conf.tmpl set -d "=" "cortx>software>kafka>servers[0]=<server-hostname-1>:<port>"
$ conf  json:///tmp/utils_setup.conf.tmpl set -d "=" "cortx>software>kafka>servers[1]=<server-hostname-2>:<port>"
$ conf  json:///tmp/utils_setup.conf.tmpl set -d "=" "cortx>software>kafka>servers[2]=<server-hostname-3>:<port>"
```
Replace `<server-FQDN>:<port>` with actual hostname and port. Your template should look like:
```Json
{
  "cortx": {
    "software": {
      "common": {
        "message_bus_type": "kafka"
      },
      "kafka": {
        "servers": [
          "ssc-vm-2345.colo.seagate.com:9200",
          "ssc-vm-2346.colo.seagate.com:9200",
          "ssc-vm-2347.colo.seagate.com:9200",
        ]
      }
    }
  }
}
```
```
$ mkdir /etc/cortx
``` 
For more details please follow [Cortx-py-utils mini provisioning ](https://github.com/Seagate/cortx-utils/wiki/cortx-py-utils-multi-node-provisioning:-Manual)

# Install Cortx-Manager on each of 3 nodes:
1. Install Cortx-manager and Cortx-cli RPM using the Following Command:
```text
$ rpm -i http://cortx-storage.colo.seagate.com/releases/eos/components/dev/multibranch/cortx-manager/EOS-18534/cortx-cli-1.0.0-488_1943e116.x86_64.rpm
$ rpm -i http://cortx-storage.colo.seagate.com/releases/eos/components/dev/multibranch/cortx-manager/EOS-18534/cortx-csm_agent-1.0.0-488_1943e116.x86_64.rpm
```
2. Fetch Machine Id and Hostname from each node using Following Command:
```text
$ cat /etc/machine-id
6b819f883aeeda321a3f66615bcca5c0
```
```text
$ hostname
ssc-vm-2345.colo.seagate.com
```

3. Update configuration templates for each phase as given below:

a. `post_install`
   * Template file path: `/opt/seagate/cortx/csm/conf/csm.post_install.tmpl.3-node`
   * Replace template fields with their corresponding values:
     * Replace `TMPL_MACHINE_ID_1` `TMPL_MACHINE_ID_2` `TMPL_MACHINE_ID_3` with machine-id of each node. Obtain by executing `$ cat /etc/machine-id` on each node.
   * Sample template for reference: [csm.post_install.tmpl.3-node.sample](https://raw.githubusercontent.com/Seagate/cortx-manager/EOS-18534/csm/conf/csm.post_install.tmpl.3-node.sample)

b. `prepare`
   * Template file path: `/opt/seagate/cortx/csm/conf/csm.prepare.tmpl.3-node`
   * Replace template fields with their corresponding values:
     * Replace `TMPL_MACHINE_ID_1` `TMPL_MACHINE_ID_2` `TMPL_MACHINE_ID_3` with machine-id of each node. Obtain by executing `$ cat /etc/machine-id` on each node.
     * Replace `TMPL_SERVER_NAME_1` `TMPL_SERVER_NAME_2` `TMPL_SERVER_NAME_3` with server name of each node Ex- `srvnode-1` `srvnode-2` `srvnode-3`
     * Replace `TMPL_SERVER_HOSTNAME_1` `TMPL_SERVER_HOSTNAME_2` `TMPL_SERVER_HOSTNAME_3` with server hostname of each node. Obtain by executing `$ hostname` on each node.
     * Replace `TMPL_CLUSTER_ID` with UUID of node. Ex: `bae4b468-565d-49df-9495-a43a5d89babc`
     * Replace `TMPL_CSM_SECRET_KEY` with CSM secrete key in encrypted form^^. Click [here](https://github.com/Seagate/cortx-manager/wiki/CORTX-Manager-Single-Node-Deployment-on-VM#for-developement-setup) for development setup
     * Replace `TMPL_SGIAM_SECRET_KEY` with S3 ldap secrete key in encrypted form^^. Click [here](https://github.com/Seagate/cortx-manager/wiki/CORTX-Manager-Single-Node-Deployment-on-VM#for-developement-setup)for development setup
   * Sample template for reference: [csm.prepare.tmpl.3-node.sample](https://raw.githubusercontent.com/Seagate/cortx-manager/EOS-18534/csm/conf/csm.prepare.tmpl.3-node.sample)

c. `config`
   * Template file path: `/opt/seagate/cortx/csm/conf/csm.config.tmpl.3-node`
   * Replace template fields with their corresponding values:
     * Replace `TMPL_MACHINE_ID_1` `TMPL_MACHINE_ID_2` `TMPL_MACHINE_ID_3` with machine-id of each node. Obtain by executing `$ cat /etc/machine-id` on each node.
     * Replace `TMPL_SERVER_NAME_1` `TMPL_SERVER_NAME_2` `TMPL_SERVER_NAME_3` with server name of each node Ex- `srvnode-1` `srvnode-2` `srvnode-3`
     * Replace `TMPL_SERVER_HOSTNAME_1` `TMPL_SERVER_HOSTNAME_2` `TMPL_SERVER_HOSTNAME_3` with server hostname of each node. Obtain by executing `$ hostname` on each node.
     * Replace `TMPL_CLUSTER_ID` with UUID of node. Ex: `bae4b468-565d-49df-9495-a43a5d89babc`
     * Replace `TMPL_CSM_SECRET_KEY` with CSM secrete key in encrypted form^^. Click [here](https://github.com/Seagate/cortx-manager/wiki/CORTX-Manager-Single-Node-Deployment-on-VM#for-developement-setup) for development setup
     * Replace `TMPL_SGIAM_SECRET_KEY` with S3 ldap secrete key in encrypted form^^. Click [here](https://github.com/Seagate/cortx-manager/wiki/CORTX-Manager-Single-Node-Deployment-on-VM#for-developement-setup) for development setup
   * Sample template for reference: [csm.config.tmpl.3-node.sample](https://raw.githubusercontent.com/Seagate/cortx-manager/EOS-18534/csm/conf/csm.config.tmpl.3-node.sample)

d. `init`
   * Template file path: `/opt/seagate/cortx/csm/conf/csm.config.tmpl.3-node`
   * Replace template feilds with their corresponding values:
     * Replace `TMPL_MACHINE_ID_1` `TMPL_MACHINE_ID_2` `TMPL_MACHINE_ID_3` with machine-id of each node. Obtain by executing `$ cat /etc/machine-id` on each node.
     * Replace `TMPL_SERVER_NAME_1` `TMPL_SERVER_NAME_2` `TMPL_SERVER_NAME_3` with server name of each node Ex- `srvnode-1` `srvnode-2` `srvnode-3`
     * Replace `TMPL_SERVER_HOSTNAME_1` `TMPL_SERVER_HOSTNAME_2` `TMPL_SERVER_HOSTNAME_3` with server hostname of each node. Obtain by executing `$ hostname` on each node.
     * Replace `TMPL_CLUSTER_ID` with UUID of node. Ex: `bae4b468-565d-49df-9495-a43a5d89babc`
     * Replace `TMPL_CSM_SECRET_KEY` with CSM secrete key in encrypted form^^. Click [here](https://github.com/Seagate/cortx-manager/wiki/CORTX-Manager-Single-Node-Deployment-on-VM#for-developement-setup) for development setup
     * Replace `TMPL_SGIAM_SECRET_KEY` with S3 ldap secrete key in encrypted form^^. Click [here](https://github.com/Seagate/cortx-manager/wiki/CORTX-Manager-Single-Node-Deployment-on-VM#for-developement-setup)  for development setup
   * Sample template for reference: [csm.init.tmpl.3-node.sample](https://raw.githubusercontent.com/Seagate/cortx-manager/EOS-18534/csm/conf/csm.init.tmpl.3-node.sample)

# For Developement Setup:
* Add following json snippet to csm configuratin template.
```Json
"DEPLOYMENT": {
    "mode": "dev"
  },
```
* Replace `TMPL_CSM_SECRET_KEY` with same as that of `TMPL_CSM_USER_KEY`.
* Replace `TMPL_SGIAM_SECRET_KEY` with same as that of `TMPL_SGIAM_USER_KEY`.
* Your sample template will look like:
```Json
"DEPLOYMENT": {
    "mode": "dev"
  },
  "cortx": {
    "software": {
      "csm": {
        "user": "csm",
        "secret": "csm"
      },
      "openldap": {
        "sgiam": {
          "user": "sgiamadmin",
          "secret": "ldapadmin"
        }
      }
    }
  },
```


# Cortx-manager mini Provisioning.

Execute py-utils mini provisioing commands along with cortx-manager mini provisioning commands on each of 3 node.

1. Post Install
```text
$ /opt/seagate/cortx/utils/bin/utils_setup post_install --config json:///tmp/utils.post_install.tmpl.3-node
:PASS

$ /opt/seagate/cortx/csm/bin/csm_setup post_install --config json:///opt/seagate/cortx/csm/conf/csm.post_install.tmpl.3-node
:PASS
```
2. Prepare
```text
$ /opt/seagate/cortx/csm/bin/csm_setup prepare --config json:///opt/seagate/cortx/csm/conf/csm.prepare.tmpl.3-node
:PASS
```
3. Config
```text
$ /opt/seagate/cortx/utils/bin/utils_setup config --config json:///tmp/utils.init.tmpl.3-node
:PASS

$ csm_setup config --config json:///opt/seagate/cortx/csm/conf/csm.config.tmpl.3-node
:PASS
```

4. Init
```text
$ /opt/seagate/cortx/csm/bin/csm_setup init --config json:///opt/seagate/cortx/csm/conf/csm.init.tmpl.3-node
:PASS
```

# Enable Start CORTX manager

1. Run Cortx-Manager using the Following Command:

```Text
# systemctl enable csm_agent
# systemctl start csm_agent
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
