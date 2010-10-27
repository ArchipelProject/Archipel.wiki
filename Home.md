# What is Archipel ?

Archipel is an Open Source project that aims to bring push notifications to virtualization orchestration using XMPP. 

Archipel relies on open source technologies like python, ejabberd, cappuccino, strophe, nginx, libvirt, KVM and even more. All of these  technologies are mixed together to create a real time orchestration solution for virtualization.

Thanks to Archipel you will be able to :

* Visualize in real time the states of virtual machines and hypervisors ;
* Send real time commands to them ;
* Communicate inside the orchestrator with other human users ;
* Organize virtual machines and hypervisors into groups and send commands to them ;
* Connect distant datacenters in a secure way using XMPP S2S communication ;
* Even use Archipel with XMPP client like GMail in order to receive your VMs notifications ;
* Avoid the presence of SPOF. If a something fails, everything else still works ;
* Use it with KVM, Xen, OpenVZ, VirtualBox, and mix them all if you want to ;
* Have a great real time interface.

[[http://antoinemercadal.fr/archipelblog/wp-content/uploads/manual/archipel_pres.png|gui]]


# Team

* Antoine Mercadal : Lead developer
* Franck Villaume : Contributor
* Alexandre Fernandez : Contributor


# Documentation

* [[General architecture of Archipel]]
* [[How-To Install using bootstrap]]
* [[How-To Compile Libvirt]]
* [[How-To Install on Mandriva]]
* [[Tools]]


# Needs

This part explain what do you need to start quickly.


## Transversal Components
github.com
* An XMPP server that allows online registration and BOSH protocol ;
* Some real HTML5 capable browser (Apple Safari 5+, Google Chrome, Firefox Dev, SeaMonkey Dev) ;

you can find sample at [[Example Configurations of Ejabbed and HTTPD]]


## Hypervisor components

* Python >= 2.5 ;
* xmpppy ;
* libvirt and its python bindings ;
* A libvirt supported virtualization engine (KVM highly recommended) ;


## GUI Part

* A web server (nginx, apache, or anything else) that had a sort of proxy module (mod_proxy for example) ;
* Javascript library Strophe (included in sources) ;
* Cappuccino Framework (no more included in sources);
* A webbroswer (Safari, Chrome, Firefox (bugged at this time) or even IE7 or 8 if you're crazy)
* An internet connection
* StropheCappuccino, that is a subrepo of ArchipelClient directory (http://github.com/primalmotion/strophecappuccino/) 
* GrowlCappuccino, that is a subrepo of ArchipelClient directory (http://github.com/primalmotion/growlcappuccino/)
* VNCCappuccino, that is a subrepo of ArchipelClient directory (http://github.com/primalmotion/vnccappuccino/) 
