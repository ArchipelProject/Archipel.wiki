## Installation on guest os
You can install all modules in your guest os to be able to run runarchipelguest script, but only archipel-core is needed for archipel-guest. so to have a clean install you can do:

`cd /path/to/ArchipelAgent/`

`cd archipel-core`

`python setup.py install`

`cd ../archpel-gurst`

`python setup.py install`

## Installation on host
just enable plugin in [MODULES] section of /etc/archipel/archipel.conf by adding:

`virtualmachineguestagent = True`

## Connectivity

Archipel automatically creates management interface (slirp) for the guest, this interface is not visible in virtual machine's virtual nic tab. 

Guest OS is able to retrieve hostname and domainname from slirp's internal dhcp server. 
