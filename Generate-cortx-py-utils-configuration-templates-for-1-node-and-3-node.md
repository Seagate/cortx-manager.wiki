## Generate cortx-py-utils configuration templates for 1-node and 3-node required post_install and config phases:

### post_install
* Template file path: `/opt/seagate/cortx/utils/conf/utils.post_install.tmpl.1-node` 
* Sample template will look like:
  ```Json
  {
   "cortx": {
    "software": {
      "common": {
        "message_bus_type": "kafka"
      },
      "kafka": {
        "servers": ["ssc-vm-1595.colo.seagate.com:9092"]
        }
      }
    }
  }
  ```
### config
* Template file path: `/opt/seagate/cortx/utils/conf/utils.config.tmpl.1-node` 
* Sample template will look like:
  ```Json
  {
   "cortx": {
    "software": {
      "common": {
        "message_bus_type": "kafka"
      },
      "kafka": {
        "servers": ["ssc-vm-1595.colo.seagate.com:9092"]
        }
      }
    }
  }
  ```