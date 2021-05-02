# Pre-Requisites Installation:

1. Setup and Install third party software : Refer wiki [Setup and Install third party software](https://github.com/Seagate/cortx-manager/wiki/Install-and-Setup-Third-party-Software)

2. Install UDS and dependent rpms.

3. Fetch Machine ID of VM using Following Command:

> $ cat /etc/machine-id

4. Create certificates required for uds configuration:

> mkdir -p /var/csm/tls/

> (openssl req -x509 -newkey rsa:4096 -keyout /var/csm/tls/native.key -nodes -out /var/csm/tls/native.crt -days 365 -subj '/C=/ST=/L=/O=/OU=/CN=/')

> (openssl req -x509 -newkey rsa:4096 -keyout /var/csm/tls/domain.key -nodes -out /var/csm/tls/domain.crt -days 365 -subj '/C=/ST=/L=/O=/OU=/CN=/')

5. Provide proper permissions to certificates created at step 4.

> chown -R cortxub:cortxub /var/csm/tls/

> chmod 700 /var/csm/tls/ && chmod 600 /var/csm/tls/*

6. Update configuration templates for each phase as given below:

WIP

7. Execute usl_setup mini provisioning steps

> usl_setup post_install --config json:///opt/seagate/cortx/csm/conf/usl.post_install.tmpl.1-node

> usl_setup prepare --config json:///opt/seagate/cortx/csm/conf/usl.prepare.tmpl.1-node

> usl_setup config --config json:///opt/seagate/cortx/csm/conf/usl.config.tmpl.1-node

> usl_setup init --config json:///opt/seagate/cortx/csm/conf/usl.init.tmpl.1-node
