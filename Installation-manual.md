Thanks for choosing Archipel and welcome to the installation manual!
This page will explain how to install Archipel, from the nightly build or from the sources.

## General tasks

This part describes how to install needed stuff for Archipel.

#### Get ejabberd
You can find a binary installer of ejabberd at [[http://www.process-one.net/en/ejabberd/downloads]], or just install it through you system's package manager. It must be at leat 2.1.6.
At this time, Archipel only supports ejabberd as XMPP server. This server can then use S2S to connect to other kind of XMPP server if you need.
Use ejabberd 2.1.X (or you want to configure multi XMPP server 2.1.6+)

#### Configure ejabberd
You need to add some modules in ejabberd (```mod_admin_extra``` and (OPTIONAL now) ```ejabberd_xmlrpc```) that may and may not be included into your ejabberd distribution. Then, the default configuration of ejabberd needs some small adjustments and you can find a sample of ejabberd.cfg. It is strongly recommended you use all the options listed here.

Everything explained here : [[Preparing Ejabberd]]

#### Register an admin account 
You need to register a XMPP admin account (if you want archipel to work out of the box, just name it ```admin```):

    # ejabberdctl register admin your.fqdn.com yourpassword

**Do not create any other account for virtual machine or hypervisor**. You can create as much as user accounts as you want.

## Archipel installation

### Fetching application

#### The nightlies
Archipel's master is automatically bundled at new commits. If you just want to use Archipel, you should use the latest nightly build. The nightlies are located at <http://nightlies.archipelproject.org>. It is very easy to install as you don't need to have the Cappuccino development environment installed.

 * Download this [[Archive|http://nightlies.archipelproject.org/latest-archipel-client.tar.gz]] for the Client
 * Download this [[Archive|http://nightlies.archipelproject.org/latest-archipel-agent.tar.gz]] for the Agent

You can be notified when a new Nightly is published by using this RSS Feed:

 * <http://build.archipelproject.org/projects/Archipel?format=rss>

#### Source code

Then you can clone the repo. You'll need a recent version of Git (at least 1.6.5) to download all submodules properly (in Debian, the right version is in the **backports** repository).

    git clone git://github.com/primalmotion/Archipel.git

### Installing the application

Follow these link to continue the installation

* [[Installation: Client]]
* [[Installation: Agent]]

