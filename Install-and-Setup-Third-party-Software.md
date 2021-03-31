# Install Third party software

```text
curl -s http://cortx-storage.colo.seagate.com/releases/cortx/third-party-deps/rpm/install-cortx-prereq.sh | bash
```

# Setup Elasticsearch service

## 1-Node Setup and 3-node Setup (Execute each of the 3-nodes)

1. Enable `elasticsearch.service`

```
systemctl enable elasticsearch.service
```
2. Start `elasticsearch.service`

```
systemctl start elasticsearch.service
```
3. Check status `elasticsearch.service`

```
systemctl status elasticsearch.service
```

# Setup Consul service

## 1-node Setup

1. Update `consul.service` file
```
$ vim /usr/lib/systemd/system/consul.service
ExecStart=/usr/bin/consul agent -dev
```

2. Reload Systemd and then Enable and Start service
```
systemctl daemon-reload
systemctl status consul
systemctl enable consul
systemctl restart consul
```

## 3-node Setup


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

