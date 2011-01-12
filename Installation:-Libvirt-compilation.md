This part explain how to compile libvirt for the needs of Archipel. Note that you should use the libvirt packaged with Archipel, and not the one distributed with your distribution. This example explains how to do this with Fedora 13.

## Prepare environment

First, install the development environment:

     # yum install "@ Development Tools"
     # yum install gnutls-devel parted-devel libxslt-devel


## Compile the libvirt and make a RPM

Go to /Archipel/Libvirt/ and then type

    # ./autogen.sh && make && make rpm

If it fails because of dependencies, just yum them.

## Install the RPM

    # cd ~/rpmbuild/RPMS
    # rpm -ivh  libvirt*

## Start Libvirt

    # service libvirtd start
    # chkconfig libvirtd on
    
