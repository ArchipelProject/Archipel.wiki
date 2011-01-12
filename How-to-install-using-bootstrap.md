# Bootstrap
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

select the component you want to install and confirm. Then go to chapter **Install Archipel Client** or
**Install Archipel Server** according to your choices.


## Install Archipel Client

### Prerequisites
The only prerequisites for building Archipel Client are:

 * SUN's JDK, not OpenJDK. (don't panic, java is only needed by the Cappuccino build tools, you can remove it after, you don't need Java to use Archipel)
 * a real WebBrowser (forgot IE it forgots us).



#### Configuration of the build

```bootstrap``` will ask you if you want to build all necessary Frameworks, apply the
Cappuccino frameworks and export the release as a flattened ready-to-run web application.
You should say ```yes``` to all questions.


    ##############################################################################
    #                                                                            #
    #                            Archipel Client                                 #
    #                                                                            #
    ##############################################################################

    Welcome to the installation script of Archipel Client. You need to have the
    Cappuccino development environment installed in order to build this software.
    You can grab it from http://cappuccino.org


     Testing environment

     * Would you like to build Cappuccino ? [y/n] :
     * Would you like to build GrowlCappuccino ? [y/n] :
     * Would you like to build VNCCappuccino ? [y/n] :
     * Would you like to build StropheCappuccino ? [y/n] :
     * Would you like to build iTunesTabView ? [y/n] :
     * Would you like to build MessageBoard ? [y/n] :
     * Would you like to build LPKit ? [y/n] :
     * Would you like to build Archipel Client ? [y/n] :
     * Would you like to apply Cappuccino Framework ? [y/n] :
     * Would you like to export Archipel ? [y/n] :
     * Where do you want to export Archipel Client ? ~/ : ~/Desktop/ArchipelRelease

     Installation information
       - build Cappuccino            : True
       - build GrowlCappuccino       : True
       - build VNCCappuccino         : True
       - build StropheCappuccino     : True
       - build iTunesTabView         : True
       - build MessageBoard          : True
       - build LPKit                 : True
       - build Archipel Client       : True
       - apply Cappuccino            : True
       - export to                   : ~/Desktop/ArchipelRelease

     * Do you confirm ? [y/n] :



#### Building

When you confirm the build starts :

    * Do you confirm ? [y/n] :
    * Building Cappuccino
    * Cappuccino builded
    * Building GrowlCappuccino
    * GrowlCappuccino builded
    * Building VNCCappuccino
    * VNCCappuccino builded
    * Building StropheCappuccino
    * StropheCappuccino builded
    * Building iTunesTabView
    * iTunesTabView builded
    * Building MessageBoard
    * MessageBoard builded
    * Building LPKit
    * LPKit builded
    * Adding Cappuccino framework
    * Cappuccino added
    * Building ArchipelClient
    * ArchipelClient built
    * Exporting archipel to ~/Desktop/ArchipelRelease
    * Archipel Client exported

    Installation is now complete.

    * Continue ? [y/n] :

#### You are done with Archipel Client
The builded version of Archipel Client is available to your export path. Just put it in a
HTTP served directory (or with Safari/WebKit nightlies, you can even launch it as ```file:///```) and you're ready
to go.

### Developer installation
Cappuccino application doesn't have to be "built". They can be run right from the source directory,
but then, the Cappuccino runtime will have to parse source on the fly. This decreases the
overall performances. But for developping needs, performances are not really necessary.
By the way, all the bundles (located in Modules.src) **have to be built**, otherwise they won't load
at all.

The really low level way to build a module is:

    cd Modules.src/MyModule/
    jake release ; jake debug
    cd ../../Modules
    ln -s Modules.src/MyModules/Build/{Debug/Release}/MyModule

and then edit Modules/modules.plist to tell Archipel to load the module :

    <dict>
        <key>folder</key>
        <string>MyModule</string>
    </dict>

All of this is a pain. So we also provide another script called ```buildArchipel``` that 
automates all these tasks.

For example, to do the exact same thing as above you can do:

    cd ArchipelClient # you must be in this directory
    ./buildArchipel -bg --modules=MyModule

That's all.

If you want to build two or more modules, separate them with commas:

    ./buildArchipel -bg --modules=Module1,Module2,...,ModuleN

If you use the ```g``` options the module plist will only contains the modules given with ```--modules```.

If you want to build all modules:

    ./buildArchipel -bag [--config=Release|Debug]

Then you can update some modules without regenerating the plist using:

    ./buildArchipel -b --modules=Module1,Module2

For more information just type

    ./buildArchipel --help

    This script build Archipel GUI according to a the following set of options.
    Copyright (c) 2010 Antoine Mercadal <antoine.mercadal@inframonde.eu>

    Usage: build.py COMMAND [CONFIG] TARGETS [OPTIONS]

        COMMAND are the following:
            -b | --build             : build the TARGETS
            -C | --clean             : clean the TARGETS builded

        CONFIG is the following:
            --config=<conf>          : <conf> can be 'release' of 'debug'. If ommited, default config is 'debug'.

        TARGETS are the following:
            -a | --all               : build all. Projects and all modules;
            -p | --project           : build only Archipel without any modules;
            -m | --allmodules        : build only all modules;
            --modules=<list>         : build a given list of module. <list> is "moduleA,moduleC" whith no space.

        OPTIONS are the following:
            -I | --installmodules    : copy all the already builded modules according to TARGET to the destination dir.
            -u | --uninstallmodules  : remove all the builded modules according to TARGET from the destination dir.
            -g | --generateplist     : generate a modules.plist file according to TARGET.
            -h | --help              : display this message
            -e | --example           : display some usage example;
            --native=<platform>      : generate a native app. platform supported are [MacOS] (case sensitive).
            --ignoremodules=<list>   : ignore list of modules. <list> is "moduleA,moduleC" whith no space.
            --exportsdk=<path>       : generate and export Archipel SDK to <path>
            --export=<path>  : export the ready to use flattened application to <path>



## Install Archipel Server

### Prerequisites
The prerequisites of Archipel Server are a little bit more complicated than the ones for Client. You'll need :
 
 * a decent version of Linux with the KVM module (fedora 12+ is great and fully tested)
 * a decent version of qemu (0.12.5 is great, and included into fedora 13)
 * a decent version of libvirt (0.8.7+) or trunk version (use the one packaged in Archipel sources).
 * python 2.6 or 2.7 (maybe 3.0 will be good)
 * a shared folder between hypervisors if you want to use live migration (drive migration isn't ready in libvirt)
 * qemu-img
 * a jabber server that fully support PubSub (XEP-0060). At this time ejabberd 2.1.6 is nearly perfect
 
When all of these are ok, you can run ```bootstrap```.


[TODO]
 