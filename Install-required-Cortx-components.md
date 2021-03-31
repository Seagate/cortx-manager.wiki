## If you have Custom-Ci build generated
1. Add cortx repos to yum-config-manager (Build link may get change)
```
$ yum-config-manager --add-repo http://cortx-storage.colo.seagate.com/releases/cortx/github/integration-custom-ci/centos-7.8.2003/custom-build-946/cortx_iso/
```
2. Install `cortx-csm_agent`, `cortx-csm_web`, `cortx-cli`, `cortx-py-utils`, `python36-cortx-prvsnr` using yum command.

```
$ yum install -y -q --nogpgcheck cortx-csm_agent cortx-csm_web  cortx-cli cortx-py-utils  python36-cortx-prvsnr
```

## If you have wish to install with individual component rpm (RPM link may get change):
* Install Cortx-manager:
```
yum install -y http://cortx-storage.colo.seagate.com/releases/cortx/github/main/centos-7.8.2003/last_successful_prod/cortx_iso/cortx-csm_agent-2.0.0-783_5dc91aa2.x86_64.rpm
```
* Install Cortx-cli:
```
yum install -y http://cortx-storage.colo.seagate.com/releases/cortx/github/main/centos-7.8.2003/last_successful_prod/cortx_iso/cortx-cli-2.0.0-783_5dc91aa2.x86_64.rpm
```
* Install Cortx-management-portal:
```
yum install -y http://cortx-storage.colo.seagate.com/releases/cortx/github/main/centos-7.8.2003/last_successful_prod/cortx_iso/cortx-csm_web-2.0.0-42_cc197fd.x86_64.rpm
```
* Install Cortx-py-utils:
```
yum install -y http://cortx-storage.colo.seagate.com/releases/cortx/github/main/centos-7.8.2003/last_successful_prod/cortx_iso/cortx-py-utils-2.0.0-196_b3a53fc.noarch.rpm
```
* Install python36-cortx-prvsnr:
```
yum install -y http://cortx-storage.colo.seagate.com/releases/cortx/github/main/centos-7.8.2003/last_successful_prod/cortx_iso/python36-cortx-prvsnr-2.0.44-99_git2adc5c76.x86_64.rpm
```