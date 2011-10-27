# Archipel, future ready orchestrator

[[http://archipelproject.org/wp-content/uploads/manual/archipel_pres.png|gui]]

#### In a nutshell
Archipel is a solution to manage and supervise virtual machines. No matter if you have a few locally on your computer or thousands through data centers, Archipel is a central solution to manage them all. You can use all libvirt-supported virtualization engines like KVM, Xen, OpenVZ or VMWare. You can perform all basic virtualization commands and many other things like live migration, VMCasts, packages, etc.

#### Real time
Archipel uses XMPP for all communication. There is no webservice or custom protocol. You just need at least one XMPP server — like eJabberd — to start playing with it. This allows Archipel to work completely real time. You never have to refresh the user interface. You'll be notified as soon as something happens. You can even use your favorite chat clients to command your infrastructure. Isn't it great to be able to open a chat conversation with your virtual machine and say things like "How are you today?" or "Hey, please reboot"?

### Links:

* Website : <http://archipelproject.org/>
* IRC Channel : <irc://irc.freenode.net/#archipel>

# Documentation

## General
* [[Supported Linux distributions|General: Supported Linux distributions]]
* [[Roadmap & Change Logs|General: Roadmap & Change Logs]]
* [[FAQ| General: FAQ]]
* [[Dealing with versions| General: Dealing with versions]]
* [[Prerequisites|General: Prerequisites]]

## Manual
* [[Architecture & Concepts]]
* [[Installation Manual]]
* [[Exploitation Manual]]
* [[User Manual]]

## Developer corner
* [[Contributing|Developer: Contributing]]
* [[Coding Guidelines|Developer: Coding Guidelines]]
* [[Toolchain of Archipel Client|Developer: Toolchain of Archipel Client]]
* [[Localization|Developer: Localization]]
* [[Reset EGG installation|Developer: Reset EGG installation]]
* [[Reset ejabberd database|Developer: Reset ejabberd database]]
* [[Develop modules|Developer: Modules]] _(Deprecated)_
* [[APIs|Developer: APIs]]

## Miscellaneous
* [[Using external jabber servers|Usage: Externaljid]] to connect to Archipel and manage VM


# Team

* Antoine Mercadal (primalmotion) : Lead developer
* Franck Villaume (nerville) : Contributor

## Professional Support
[![Image](http://archipelproject.org/wp-content/themes/ArchipelWPTemplate/img/trivialdev.png)](http://trivialdev.com "TrivialDev Corporate website")

* TrivialDev, the company behind Archipel, setup a complete professional offers around Archipel and much more. <http://trivialdev.com>
