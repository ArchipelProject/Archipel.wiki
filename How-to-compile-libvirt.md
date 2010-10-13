This part explain how to compile libvirt for the needs of Archipel. Note that you should use the libvirt packaged with Archipel, and not the one distributed with your distribution. This example explains how to do this with Fedora 13.

## Prepare environment

First, install the development environment:

     # yum install "@ Development Tools"
     # yum install gnutls-devel parted-devel


## Compile the libvirt

Go to /Archipel/Libvirt/ and then type

    # ./autogen.sh && make && make install

## Create a RPM

From /Archipel/Libvirt/ type:

    # make rpm

If it fails because of dependencies, just yum them.

