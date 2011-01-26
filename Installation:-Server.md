This part will guide you trough the installation of the the server.

## Prerequisites

The prerequisites of Archipel Server are a little bit more complicated than the ones for Client. You'll need :
 
 * a decent version of Linux with the KVM module (fedora 13+ is great and fully tested)
 * a decent version of qemu (0.12.5 is great, and included into fedora 13)
 * a decent version of libvirt (0.8.7+) or trunk version (use the one packaged in Archipel sources).
 * python 2.5 or 2.6
 * a shared folder between hypervisors if you want to use live migration (drive migration isn't ready in libvirt)
 * qemu-img
 
When all of these are ok, you can run ```bootstrap```.

## Configuration of the installation
Run bootstrap and choose you want to install the Archipel Server. It will ask you a couple of questions. If this is your first installation you should use the default values.

    ###############################################################################
    #                                                                             #
    #                            Archipel Server                                  #
    #                                                                             #
    ###############################################################################
    
    Welcome to the installation script of ArchipelServer. 
    Note that you must be root in order to install this software. Please answer the 
    following questions.
    
    
     Testing environment
    
     * Would you like to install needed python eggs ? [y/n] : y
     * Would you like to install Archipel binary ? [y/n] : y
     * Where do you want to install ArchipelServer ? [/usr/bin] : 
     * Would you like to install Archipel default configuration ? [y/n] : y
     * Where do you want to install configuration ? [/etc/archipel] : /tmp/            
     * Would you like to create Archipel data folder ? [y/n] : y
     * Where do you want to ArchipelServer stores its datas ? [/var/lib/archipel] :
     * Would you like to create Archipel log folder ? [y/n] : y
     * Where do you want to store the log files ? [/var/log/archipel] : 
     * Would you like to configure Archipel working folders (store all virtualization info) ? [y/n] : y
     * Where do you want to store drives ? [/vm/drives] : 
     * Where do you want to shared isos ? [/vm/iso] :
     * Where do you want to store tmp files ? [/vm/tmp] :
     * Where do you want to vmcasts repository ? [/vm/repo] :
     * Where do you want to downloaded vmcasts ? [/vm/vmcasts] :
     * Would you like to install the init script ? [y/n] : y
     * Where do you want to install init script ? [/etc/init.d] :
     * Would you like to start archipel with the system ? [y/n] : y
     * Would you like to generate the VNC certificates ? [y/n] : y
     * Would you like to configure Archipel server ? [y/n] : y
    
     Installation information
       - install eggs         : True
       - binary folder        : /usr/bin
       - data folder          : /var/lib/archipel
       - log folder           : /var/log/archipel
       - working folders      : 
            - folder for repo: /vm/repo
            - folder for tmp: /vm/tmp
            - folder for vmcasts: /vm/vmcasts
            - folder for iso: /vm/iso
            - folder for drives: /vm/drives
       - configuration folder : /etc/archipel
       - install init script  : /etc/init.d
       - start with system    : True
       - configure            : True
     * Do you confirm ? [y/n] : 

When you are ok, confirm. Then it will start to install.

     * Installing needed python eggs
    
    *******************************************************************************
    install_dir /usr/lib/python2.6/site-packages/
    Searching for xmpppy
    Best match: xmpppy 0.5.0rc1
    Processing xmpppy-0.5.0rc1-py2.6.egg
    xmpppy 0.5.0rc1 is already the active version in easy-install.pth
    
    Using /usr/lib/python2.6/site-packages/xmpppy-0.5.0rc1-py2.6.egg
    Processing dependencies for xmpppy
    Finished processing dependencies for xmpppy
    Searching for sqlobject
    Best match: SQLObject 0.14.1
    Processing SQLObject-0.14.1-py2.6.egg
    SQLObject 0.14.1 is already the active version in easy-install.pth
    Installing sqlobject-admin script to /usr/bin
    
    Using /usr/lib/python2.6/site-packages/SQLObject-0.14.1-py2.6.egg
    Processing dependencies for sqlobject
    Finished processing dependencies for sqlobject
    Searching for apscheduler
    Best match: APScheduler 1.3.1
    Processing APScheduler-1.3.1-py2.6.egg
    APScheduler 1.3.1 is already the active version in easy-install.pth
    
    Using /usr/lib/python2.6/site-packages/APScheduler-1.3.1-py2.6.egg
    Processing dependencies for apscheduler
    Finished processing dependencies for apscheduler
    *******************************************************************************
     * Needed eggs installed
     - installation ArchipelServer binary to /usr/bin
     - installing configuration in /vm/
     - creating folder /var/lib/archipel
     - creating working repo folder at /vm/repo
     - creating working tmp folder at /vm/tmp
     - creating working vmcasts folder at /vm/vmcasts
     - creating working iso folder at /vm/iso
     - creating working drives folder at /vm/drives
     - installing init script to  /etc/init.d
     - setting archipel to be started with system
     - generating the certificates for VNC
    
    *******************************************************************************
    Generating a 2048 bit RSA private key
    ....+++
    ..............+++
    writing new private key to '/etc/archipel/vnc.pem'
    -----
    You are about to be asked to enter information that will be incorporated
    into your certificate request.
    What you are about to enter is what is called a Distinguished Name or a DN.
    There are quite a few fields but you can leave some blank
    For some fields there will be a default value,
    If you enter '.', the field will be left blank.
    -----
    Country Name (2 letter code) [XX]:FR  
    State or Province Name (full name) []:Antoine Mercadal
    Locality Name (eg, city) [Default City]:Paris
    Organization Name (eg, company) [Default Company Ltd]:Archipel
    Organizational Unit Name (eg, section) []:
    Common Name (eg, your name or your server's hostname) []:ramucho
    Email Address []:primalmotion@archipelproject.org
    *******************************************************************************

Note at this time, you need to set information for the creation of the VNC certificates. When this is done, it will ask you about information to generate the configuration file:

    * [GLOBAL] General execution directory [/usr/bin/ArchipelServer] : 
    * [GLOBAL] Hypervisor IP [auto] : 
    * [GLOBAL] Libvirt URI [qemu:///system] : 
    * [GLOBAL] Archipel admin account [admin@xmppserver] : admin@your.fqdn.org
    * [MODULES] Use module hypervisor health [y/n] : 
    * [MODULES] Use module hypervisor network [y/n] : 
    * [MODULES] Use module media management [y/n] : 
    * [MODULES] Use module geolocalization [y/n] : 
    * [MODULES] Use module VMCasting [y/n] : 
    * [MODULES] Use module snapshoting [y/n] : 
    * [MODULES] Use module OOM [y/n] : 
    * [MODULES] Use module scheduler [y/n] : 
    * [MODULES] Use module XMPPServer [y/n] : 
    * [MODULES] Use module iPhone Notification [y/n] : 
    * [HYPERVISOR] Hypervisor XMPP JID [hypervisor@xmppserver] : hypervisor@your.fqdn.org
    * [HYPERVISOR] Hypervisor XMPP password [password] : 
    * [HYPERVISOR] Hypervisor name [auto] : 
    * [HYPERVISOR] Hypervisor database path [/var/lib/archipel/hypervisor.sqlite3] : 
    * [HYPERVISOR] Hypervisor permissions database path [//var/lib/archipel/hypervisor-permissions.sqlite3] : 
    * [HYPERVISOR] path for virtual machine names list [/usr/bin/ArchipelServer/names.txt] : 
    * [VIRTUALMACHINE] Virtual machines base path [/vm/drives] : 
    * [VIRTUALMACHINE] Virtual machines XMPP password size [32] : 
    * [VIRTUALMACHINE] Virtual machines VNC certificate [/etc/init.d/vnc.pem] : 
    * [VIRTUALMACHINE] Use only SSL connection for VNC [y/n] : n
    * [LOGGING] Logging level [info] : 
    * [LOGGING] Log file [/var/log/archipel/archipel.log] : 
    * [HEALTH] Health database path [/var/lib/archipel/health.sqlite3] : 
    * [HEALTH] Collection interval [5] : 
    * [HEALTH] Max rows before purge [50000] : 
    * [HEALTH] Max cached rows [200] : 
    * [MEDIAS] Path of common ISO [/vm/iso] : 
    * [GEOLOCALIZATION] Geolocalization mode (manual/auto) [auto] : 
    * [GEOLOCALIZATION] Latitude (manual mode) [0.0] : 
    * [GEOLOCALIZATION] Longitude (manual mode) [0.0] : 
    * [GEOLOCALIZATION] Service URL (auto mode) [ipinfodb.com] : 
    * [GEOLOCALIZATION] Service request (auto mode) [/ip_query.php] : 
    * [GEOLOCALIZATION] Service request method (auto mode) [GET] : 
    * [GEOLOCALIZATION] XML root node (auto mode) [Response] : 
    * [VMCASTING] Repo path [/vm/repo] : 
    * [VMCASTING] Temp path [/vm/tmp] : 
    * [VMCASTING] Name [Local VM Cast of $HOSTNAME] : 
    * [VMCASTING] Description [This is the vmcast feed of the hypervisor $HOSTNAME] : 
    * [VMCASTING] UUID [b3073cf4-1e5a-11e0-90d8-0016d4e7e91f] : 
    * [VMCASTING] Public URL [http://127.0.0.1/vmcasts/] : 
    * [VMCASTING] Index file [rss.xml] : 
    * [VMCASTING] Language [en-us] : 
    * [VMCASTING] Physical path [/vm/vmcasts] : 
    * [VMCASTING] Refresh interval [60] : 
    * [VMCASTING] Supported disks extensions [.qcow2;.qcow;.img;.iso] : 
    * [OOMKILLER] OOM database path [/var/lib/archipel/oom.sqlite3] : 
    * [SCHEDULER] Scheduler database path [/var/lib/archipel/scheduler.sqlite3] : 
    * [XMPPSERVER] XMPP server control tool path [/sbin/ejabberdctl] : 
    
    Installation is now complete.
    
    
    * Continue ? [y/n] :

Then you press ```y``` : your copy of ArchipelServer is now ready.

## Post install things

If you just installed your Ejabberd server, you need to create two pubsub nodes to store roles and tags. *Go to* (not just run from another directory) to ```/usr/bin/ArchipelServer/tools``` and run

    # arch-tagnode --jid=admin@FQDN --password=YOURPASSWORD --create
    # arch-rolesnode --jid=admin@FQDN --password=YOURPASSWORD --create

More informations about these tools can be found in the [[Tools]] page.

 