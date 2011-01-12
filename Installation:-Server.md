This part will guide you trough the installation of the the server.

## Prerequisites
The prerequisites of Archipel Server are a little bit more complicated than the ones for Client. You'll need :
 
 * a decent version of Linux with the KVM module (fedora 13+ is great and fully tested)
 * a decent version of qemu (0.12.5 is great, and included into fedora 13)
 * a decent version of libvirt (0.8.7+) or trunk version (use the one packaged in Archipel sources).
 * python 2.6 or 2.7 (maybe 3.0 will be good)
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
     * Where do you want to ArchipelServer stores its datas ? [/var/lib/archipel] : /tmp/archipel-data
     * Would you like to create Archipel log folder ? [y/n] : y
     * Where do you want to store the log files ? [/var/log/archipel] : 
     * Would you like to configure Archipel working folders (store all virtualization info) ? [y/n] : y
     * Where do you want to store drives ? [/vm/drives] : /tmp/drives
     * Where do you want to shared isos ? [/vm/iso] : /tmp/iso
     * Where do you want to store tmp files ? [/vm/tmp] : /tmp/tmp
     * Where do you want to vmcasts repository ? [/vm/repo] : /tmp/repo
     * Where do you want to downloaded vmcasts ? [/vm/vmcasts] : /tmp/vmcasts
     * Would you like to install the init script ? [y/n] : y
     * Where do you want to install init script ? [/etc/init.d] : /tmp/
     * Would you like to start archipel with the system ? [y/n] : y
     * Would you like to generate the VNC certificates ? [y/n] : y
     * Would you like to configure Archipel server ? [y/n] : y
    
     Installation information
       - install eggs         : True
       - binary folder        : /usr/bin
       - data folder          : /tmp/archipel-data
       - log folder           : /var/log/archipel
       - working folders      : 
            - folder for repo: /tmp/repo
            - folder for tmp: /tmp/tmp
            - folder for vmcasts: /tmp/vmcasts
            - folder for iso: /tmp/iso
            - folder for drives: /tmp/drives
       - configuration folder : /tmp/
       - install init script  : /tmp/
       - start with system    : True
       - configure            : True


 