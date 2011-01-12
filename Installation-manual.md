# Archipel installation manual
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
You need to register a XMPP admin account (if you want archipel to work out of the box, just name it ```admin```:

    # ejabberdctl register admin your.fqdn.com yourpassword

Do not create any other account for virtual machine or hypervisor. You can create as much as user account as you want.

### Clone repository

Then you can clone the repo and run the ```bootstrap```.

    git clone https://primalmotion@github.com/primalmotion/Archipel.git
    cd Archipel
    ./bootstrap

### Initialization of submodules

The bootstrap will first checks if all Archipel's submodules are initialized. While you just cloned the
repository, they aren't. So it will start to run ```git submodule update --init```.

    ##############################################################################
    #                                                                            #
    #                        Archipel Submodules                                 #
    #                                                                            #
    ##############################################################################

    It seems that your local copy hasn't its submodules initialized. Bootstrap
    will initialize it for you. Please wait.



    Submodule 'GrowlCappuccino'
    Submodule 'LPKit'
    Submodule 'MessageBoard'
    Submodule 'StropheCappuccino'
    Submodule 'VNCCappuccino'
    Submodule 'iTunesTabView'

    [...]

     * Continue ? [y/n] :

When this is ok, ```bootstrap``` won't ask you to update submodules as it will have touched a
file named ```.submodules_initialized```. If you want to retry sync, just remove this file and run
```bootstrap``` again


### Selection of components

Now ```bootstrap``` will ask you what components you want to build.

    ##############################################################################
    #                                                                            #
    #                                Archipel                                    #
    #                                                                            #
    ##############################################################################

    Copyright (C) 2010 Antoine Mercadal <antoine.mercadal@inframonde.eu>
    This program is free software: you can redistribute it and/or modify
    it under the terms of the GNU Affero General Public License as
    published by the Free Software Foundation, either version 3 of the
    License, or (at your option) any later version. For more information
    about the licence see <http://www.gnu.org/licenses/>

    Welcome to the installation script of Archipel. Installation is automatic and
    default values should be ok most of the time.


     * Would you like to install Archipel Server ? [y/n] : n
     * Would you like to install Archipel Client ? [y/n] : y


    We will now execute the following installation:
     - Archipel Client

     * Do you confirm ? [y/n] :

select the component you want to install and confirm. 

Then, according to your choices, go to chapter 

* [[Install Archipel Client]]
* [[Install Archipel Server]]


