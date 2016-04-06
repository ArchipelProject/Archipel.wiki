# Archipel, future ready orchestrator

[[http://archipelproject.org/Images/logo.png]]

#### In a nutshell
Archipel is a solution to manage and supervise virtual machines. No matter if you have a few locally on your computer or thousands through data centers, Archipel is a central solution to manage them all. You can use all libvirt-supported virtualization engines like KVM, Xen. You can perform all basic virtualization commands and many other things like live migration, VMCasts, packages, etc.

#### Real time
Archipel uses XMPP for all communication. There is no webservice or custom protocol. You just need at least one XMPP server — like eJabberd — to start playing with it. This allows Archipel to work completely in real time. You never have to refresh the user interface. You'll be notified as soon as something happens. You can even use your favorite chat clients to command your infrastructure. Isn't it great to be able to open a chat conversation with your virtual machine and say things like "How are you today?" or "Hey, please reboot"?

### Links:

* Website: <http://archipelproject.org/>
* IRC Channel: <irc://irc.freenode.net/#archipel>

# Important Note

Due to major changes in latest ejabberd release, and prior to beta7 tagging

* Archipel is now **only** certified for ejabberd 15.04 minimun (16.03 recommended)
* Default service for the UI is now using **websocket** (ws://). You can still use bosh if needed see [[here|Archipel GUI's property list file]]
* The central-agent is now **required** for xmpp management and ejabberd users fetching (Like in permission tab).
* The XMPP Server Management toolbar has been moved as central-agent module. 

# Documentation

## General
* [[Supported Linux distributions|General: Supported Linux distributions]]
* [[Roadmap & Change Logs|General: Roadmap & Change Logs]]
* [[FAQ| General: FAQ]]
* [[Dealing with versions| General: Dealing with versions]]
* [[Prerequisites|General: Prerequisites]]

## Give a try !

The easiest way to try out Archipel is to use Vagrant.

* [Your Archipel sandbox in 10 minutes using vagrant/puppet](https://github.com/ArchipelProject/puppet-archipel)

## Manual
* [[Architecture & Concepts]]
* [[Installation Manual]]
* [[Exploitation Manual]]
* [[Security Concerns]]
* [[Using WebSockets]]
* [[User Manual]]
* [[Archipel Node Stateless OS | ANSOS: Archipel Node Stateless OS]]

## Developer corner
* [[Contributing|Developer: Contributing]]
* [[Coding Guidelines|Developer: Coding Guidelines]]
* [[Toolchain of Archipel Client|Developer: Toolchain of Archipel Client]]
* [[Localization|Developer: Localization]]
* [[Reset EGG installation|Developer: Reset EGG installation]]
* [[Reset ejabberd database|Developer: Reset ejabberd database]]
* [[Develop modules|Developer: Modules]] _(Deprecated)_
* [[APIs|Developer: APIs]]
* [[3rd party tools|Developer: 3rd party tools]]

## Miscellaneous
* [[Using external jabber servers|Usage: Externaljid]] to connect to Archipel and manage VMs
