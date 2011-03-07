This page will explain how to install Archipel, from the nightly build or from the sources.

## The nightlies
Archipel's master is automatically bundled about once a day. If you just want to use Archipel, you should use the latest nightly build. The nightlies are located at <http://nightlies.archipelproject.org>. It is very easy to install as you don't need to have the Cappuccino development environment installed.

 * For the client, just download the [[Archive|http://nightlies.archipelproject.org/latest-archipel-client.tar.gz]] and uncompress it in an HTTP served directory. That's all.
 * For the agent, download the [[Archive|http://nightlies.archipelproject.org/latest-archipel-agent.tar.gz]] in some folder, and run ```# ./buildAgent -d```. It will force the installation of the development version. 

If you want to develop on Archipel, then the nightly build is not for you, and you can continue reading this page.

## General tasks

### Install ejabberd
At this time, Archipel only supports ejabberd as XMPP server. This server can then use S2S to connect to other kind of XMPP server if you need.
Use ejabberd 2.1.X (or you want to configure multi XMPP server 2.1.6+)

#### Get ejabberd
You can find a binary installer of ejabberd at [[http://www.process-one.net/en/ejabberd/downloads]], or just install it through you system's package manager.

#### Configure ejabberd
The default configuration of ejabberd needs some small adjustment and you can find a sample of ejabberd.cfg at [[Ejabberd configuration sample]]. It is strongly recommended you use all the options listed here.

#### Register an admin account 
You need to register a XMPP admin account (if you want archipel to work out of the box, just name it ```admin```):

    # ejabberdctl register admin your.fqdn.com yourpassword

**Do not create any other account for virtual machine or hypervisor**. You can create as much as user accounts as you want.

### Clone repository

Then you can clone the repo. You'll need a recent version of Git (at least 1.6.5) to download all submodules properly (in Debian, the right version is in the **backports** repository).

    git clone git://github.com/primalmotion/Archipel.git
    cd Archipel

## Next 

Then, according to your choices, go to chapter 

* [[Installation: Client]]
* [[Installation: Agent]]