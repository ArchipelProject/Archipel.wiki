## Installation on guest os
You can install all modules in your guest os to be able to run runarchipelguest script, but only archipel-core is needed for archipel-guest. so to have a clean install you can do:

`cd /path/to/ArchipelAgent/`

`cd archipel-core`

`python setup.py install`

`cd ../archipel-guest`

`python setup.py install`

## Installation on host
just enable plugin in [MODULES] section of /etc/archipel/archipel.conf by adding:

`virtualmachineguestagent = True`

## Connectivity

Archipel automatically creates management interface (slirp) for the guest, this interface is not visible in virtual machine's virtual nic tab. 
Mac address of this management interface is always `92:42:ce:df:64:61`, making it a lot easier to expect this interface and rename it to something to prevent confusion with real ethernet interfaces

### Saving Hostname via dhcp

some distributions ignore received hostname from dhcp server, you will need to a hook script like this to dhclient exit code:
```bash
    #!/bin/sh
    hostname $new_host_name
```

Guest OS is able to retrieve hostname and domainname from slirp's internal dhcp server. 

### DNS
upon starting agent tries to resolve xmpp server of its domainname (already provided by dhcp)
thanks to slirp mechanism, if your host is able to resolve domainname xmpp server, your slirp guest should do as well.
