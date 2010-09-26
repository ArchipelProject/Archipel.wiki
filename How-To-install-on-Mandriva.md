# Installation on Mandriva Linux

**WARNING: This page is outdated and needs updates**

The purpose of this page is to present how to install **Archipel on Mandriva 2010.0**. This current installation provides you an localhost based solution. If you want more, think about fqdn everywhere is needed.


## rpm prerequisite

you must have these rpms install on your machine :

* qemu, libvirt-utils, python-libvirt, python-setuptools, ejabberd, mercurial, git, sun jdk, apache httpd

to install them, execute the command as root user and answer yes to the dependency question :

* urpmi qemu libvirt-utils python-libvirt python-setuptools mercurial git java-1.6.0-sun apache-mpm-prefork


## xmpppy python extension
you have to add xmpppy egg to your python environment, execute the following command as root :

* easy_install xmpppy


### configuration

* ejabberd (warning : currently ejabberd-2.1.2-2mdv2010.0 is a little bit broken more info https://qa.mandriva.com/process_bug.cgi)
** modify the max_stanza_size for the ejabberd_c2s listening port. By default, the value is 65536. New value is 65536000
** modify the normal shape rate. By default, the value is 1000. New value is 1000000.
** start ejabberd service. Execute as root the command :
***/etc/init.d/ejabberd start
** register a default user account. Execute as root the command :
*** su ejabberd -c 'ejabberdctl register //your_user// localhost //your_password//'

* libvirtd
** modify /etc/libvirtd/qemu.conf. Uncomment the vnc_listen line.
** start libvirtd service. Execute as root the command :
***/etc/init.d/libvirtd start


### cappucino

* get the source
** git clone git://github.com/280north/cappuccino.git
* build it as root
** cd //your_cappuccino_directory//
** ./bootstrap.sh (answer yes when needed or let default values)
** . ~/.bash_profile
** jake install


### growlcappucino

* get the source
** git clone https://github.com/primalmotion/growlcappuccino
* build it as root
** cd //your_growlcappuccino_directory//
** export CONFIG=Release
** jake
* install the new package into cappuccino
** cd Build/Release
** cp -a GrowlCappuccino /usr/local/narwhal/packages/cappuccino/Frameworks/


### strophecappuccino

* get the source
** git clone https://github.com/primalmotion/strophecappuccino
* build it as root
** cd //your_strophecappuccino_directory//
** export CONFIG=Release
** jake
* install the new package into cappuccino
** cd Build/Release
** cp -a StropheCappuccino /usr/local/narwhal/packages/cappuccino/Frameworks/


### vnccappuccino

* get the source
** git clone https://github.com/primalmotion/vnccappuccino
* build it as root
** cd //your_vnccappuccino_directory//
** export CONFIG=Release
** jake
* install the new package into cappuccino
** cd Build/Release
** cp -a VNCCappuccino /usr/local/narwhal/packages/cappuccino/Frameworks/


### archipel gui side

* get the source
** git clone https://github.com/primalmotion/archipel
* build it
** cd //your_archipel_directory//
** export PATH=/usr/local/narwhal/bin:$PATH
** export CAPP_BUILD=//your_cappuccino_directory///Build
** capp gen -lf ArchipelClient
** cd ArchipelClient/Frameworks
** ln -s /usr/local/narwhal/packages/cappuccino/Frameworks/GrowlCappuccino
** ln -s /usr/local/narwhal/packages/cappuccino/Frameworks/StropheCappuccino
** ln -s /usr/local/narwhal/packages/cappuccino/Frameworks/VNCCappuccino
** cd ..
** ./buildArchipel -bag --config=Release
* create your virtualhost in your apache httpd conf
** DocumentRoot = ///your_archipel_directory///Build/Release/Archipel
* test the gui side
** launch your browser
** open http://your_virtualhost
** you should get the login view
*** first field : the user you declare in ejabberd
*** second field : the password of this user
*** bosh service : http://your_virtualhost:5280/http-bind


### archipel server side

* As root user do all these :
* create the needed directories for VM 
** mkdir -p ///your_path///vm/{drives,iso,tmp,repo}
* create the needed directories for vmcasting
** mkdir -p ///your_path///www/vmcasts
* modifiy the configuration file to reflect the values for the different directories you just create
* edit and modify the archipel startup script to reflect your configuration
* create a symlink :
** cd /usr/bin && ln -s qemu-kvm kvm
* start the service using the archipel startup script
** ./archipel start
