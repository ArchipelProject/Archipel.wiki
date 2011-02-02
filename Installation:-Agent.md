This part will guide you through the installation of the agent.

## Prerequisites

The prerequisites of Archipel Agent are a little bit more complicated than the ones for Client. You'll need :
 
 * a decent version of Linux with the KVM module (fedora 13+ is great and fully tested)
 * a decent version of qemu (0.12.5 is great, and included into fedora 13)
 * a decent version of libvirt (0.8.7+) or trunk version (use the one packaged in Archipel sources).
 * python 2.5, 2.6 or 2.7
 * a shared folder between hypervisors if you want to use live migration (drive migration isn't ready in libvirt)
 * qemu-img
 * python setuptools, in order to be able to run easy_install
 * subversion (in order to get some archipel dependencies like SQLObject using easy_install)
 

## Installation from published package on Pypi

As root, run from your hypervisor:

    # easy_install archipel-agent

Wait a second easy_install compute dependencies. When it is done just run post install script

    # archipel-initinstall

Finally go to ```/etc/archipel/archipel.conf``` and replace the first token with your Ejabberd FQDN. Then run

    # /etc/init.d/archipel start


## Installation from the sources or nightlies

This is quite the same process, as you give ```/path/to/ArchipelAgent/``` to ```easy_install```:

    # easy_install /path/to/ArchipelAgent/

And continue like described in first section

## Post install things

If you just installed your Ejabberd server, you need to create two pubsub nodes to store roles and tags. *Go to* (not just run from another directory) to ```/usr/bin/ArchipelAgent/tools``` and run

    # archipel-tagnode --jid=admin@FQDN --password=YOURPASSWORD --create
    # archipel-rolesnode --jid=admin@FQDN --password=YOURPASSWORD --create

More information about these tools can be found in the [[Tools]] page.


## Update Archipel Agent

To update archipel-agent when a new egg is pushed, you just have to run

    # easy_install -U archipel-agent
    # /etc/init.d/archipel restart

(You may want in certain circumstances also run ```archipel-initinstall``` if configuration file changed, but most of the time, you should not need to run this script again)


 