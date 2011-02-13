Archipel comes with a powerfull script named ```bootstrap```. This script is able to build and install both side
of Archipel (server and client). It is an interactive script that will ask you some question.

## General tasks

### Install ejabberd
At this time, Archipel only supports ejabberd as XMPP server. This server can then use S2S to connect to other kind of XMPP server if you need.
Use ejabberd 2.1.X (or you want to configure multi XMPP server 2.1.6+)

#### Get ejabberd
You can find binary installer of ejabberd at [[http://www.process-one.net/en/ejabberd/downloads]]. 

#### Configure ejabberd
The default configuration of ejabberd needs some small adjustment and you can find a sample of ejabberd.cfg at [[Ejabberd configuration sample]]

#### Register an admin account 
You need to register a XMPP admin account (if you want archipel to work out of the box, just name it ```admin```):

    # ejabberdctl register admin your.fqdn.com yourpassword

**Do not create any other account for virtual machine or hypervisor**. You can create as much as user accounts as you want.

### Clone repository

Then you can clone the repo and run the ```bootstrap```.

    git clone git://github.com/primalmotion/Archipel.git
    cd Archipel

## Next 

Then, according to your choices, go to chapter 

* [[Installation: Client]]
* [[Installation: Agent]]



