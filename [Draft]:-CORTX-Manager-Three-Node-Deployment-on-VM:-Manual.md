# Baseline to be made available:
1. CentOS 7.8 VM
2. Consul Version 1.7.8
3. Elasticsearch Version 6.8.8 Open Source

# Pre-Requisites Installation:
## _**Execute every command on each node**_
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

# Install Cortx-Manager:
1. Install Cortx-managment-portal, Cortx-manager and Cortx-cli RPM using the Following Command:
```text
$ sudo rpm -i http://cortx-storage.colo.seagate.com/releases/cortx/components/github/main/centos-7.8.2003/dev/csm-web/26/cortx-csm_web-2.0.0-26_72fcbdd.x86_64.rpm
$ sudo rpm -i http://cortx-storage.colo.seagate.com/releases/cortx/components/github/main/centos-7.8.2003/dev/csm-agent/72/cortx-cli-1.0.0-72_69e9d598.x86_64.rpm
$ sudo rpm -i http://cortx-storage.colo.seagate.com/releases/cortx/components/github/main/centos-7.8.2003/dev/csm-agent/72/cortx-csm_agent-1.0.0-72_69e9d598.x86_64.rpm
```
2. Fetch Machine Id using Following Command:
```text
$ cat /etc/machine-id
``` 
e.g:
```text
# cat /etc/machine-id
6b819f883aeeda321a3f66615bcca5c0
```
