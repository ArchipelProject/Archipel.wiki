This page assumes you have a working installation of the EJabberd and Archipel Agent, as described in the [[Installation Manual]]. It will guide you through the first steps in Archipel GUI, and will explain its basic operations.


## Connecting to Archipel GUI

Enter the URL of the HTTP served directory where Archipel GUI is installed in your browser. After a small pre-loading phase, the connection prompt will open.

[[http://dl.dropbox.com/u/7451919/Archipel%20Manual%20Arts/Screenshot%202011-05-20%20%C3%A0%2014.22.02.PNG]]

Enter the following information (all the fields must be filled):

* **Jabber ID**: your XMPP admin account, which must be like ```admin@your.fqdn.fr```
* **Password**: the password associated with the admin account
* **BOSH Service**: the BOSH URL of your XMPP server. If you use our sample conf for Ejabberd, it should be ```http://your.fqdn.fr:5280/http-bind```
* **Remember**: remember credentials (will connect automatically at next loading of Archipel)

> Usually, your BOSH hostname is the same as the domain of your JID.

Then click on the Connect button.

## General preferences

The user's preferences for Archipel are linked with a JID. This means that all information in the Preferences window will be stored in the XMPP account of the user and will be persistent over reload, or switching browsers or computers.

The Preferences window contains several tabs, one named "General" and several others. The other tabs are dynamic module preferences. To get more information about a module's user preferences, see its documentation (which doesn't exist yet :)).

To access preferences, Select the "Archipel" menu, and then "Preferences".

[[http://dl.dropbox.com/u/7451919/Archipel%20Manual%20Arts/Screenshot%202011-05-20%20%C3%A0%2014.48.55.PNG]]

> You may also type ```CMD + ,``` on a Mac, or ```CTRL + ,``` to open this panel


This will open the Preferences window:

[[http://dl.dropbox.com/u/7451919/Archipel%20Manual%20Arts/Screenshot%202011-05-20%20%C3%A0%2014.49.08.PNG]]


### Description of the General options

 * **Welcome page URL**: The URL of the page that will be displayed when no entity is selected.
 * **Module loading delay time**: The time to wait before actually loading a module when an entity is selected.
 * **BOSH Resource**: The XMPP resource to use. It can be whatever you want, just keep in mind that a JID cannot be connected several times with the same resource.
 * **Language**: The language of the user interface (changing this will require a reload of the web interface).
 * **Use animation**: Use eye candy animations.
 * **XMPP Monitoring**: Enable the traffic LED activity (this decreases performance).
 * **Updates**: If checked, Archipel will search for new versions at connection.
 * **Display welcome message**: Open the first connection window.
 * **Debug level**: Set the level at which to store logs. All logs are printed in the JavaScript console of your browser.

The _Reset button_ resets all the custom preferences to their factory defaults.


## Adding your hypervisor

To communicate with Archipel agents, you need to add them in your roster (list of contacts). This is the exact same system you would use with your GMail account when you want to communicate with someone.
You must ask the hypervisor for a _subscription request_. Then hypervisor then checks whether you have permission to talk with it and if you do, it will accept your subscription request. 

To add your hypervisor, click on the bottom left "+" button and select "Add a contact".

[[http://dl.dropbox.com/u/7451919/Archipel%20Manual%20Arts/Screenshot%202011-05-20%20%C3%A0%2013.44.58.PNG]]


Enter the JID of your hypervisor. It should be ```myfqdn@myfqdn``` if this is your first or only hypervisor. You also can choose to name it. This name is just the nickname you want to use in your own roster. It is not visible to others. If you leave this field blank, the actual name of the hypervisor will be used. You will be able to change this later.

> Note: the account is in general account@jabberserver where account is the value set in archipel.conf for ```hypervisor_xmpp_jid```.

[[http://dl.dropbox.com/u/7451919/Archipel%20Manual%20Arts/Screenshot%202011-05-20%20%C3%A0%2013.45.49.PNG]]

Then your hypervisor will be added to your roster.


## Creating a virtual machine

In Archipel, virtual machines are XMPP entities, just like the hypervisors. They have their own JID and own roster. In order to create a virtual machine, you have to ask one hypervisor to do it for you. Then the virtual machine will be created, and it will ask you a _subscription request_ when it will be ready.

Select your hypervisor from your roster then select the tab named "Virtual Machines":

[[http://dl.dropbox.com/u/7451919/Archipel%20Manual%20Arts/Screenshot%202011-05-20%20%C3%A0%2014.07.24.PNG]]

Click on the bottom "+" button, and enter the name of the virtual machine. This is name **cannot be changed**. You will be able to change the display name (nickname) but never the name. If you leave this field blank, Archipel will pick up a random name, from a list of named asteroids in our solar system.

[[http://dl.dropbox.com/u/7451919/Archipel%20Manual%20Arts/Screenshot%202011-05-20%20%C3%A0%2013.46.35.PNG]]

Once the virtual machine has been initialized, you must answer its _subscription request_:

[[http://dl.dropbox.com/u/7451919/Archipel%20Manual%20Arts/Screenshot%202011-05-20%20%C3%A0%2013.47.52.PNG]]

Then the virtual machine will appear in your roster in a _Not defined_ status. The virtual machine is now ready to be configured. Create and connect a virtual hard drive, connect an ISO image or add whatever other media you may need, and your virtual machine will be ready to boot. Don't forget to configure a NIC if you need network connectivity on the VM.

## Creating a group

You can sort entities into groups. Groups can also be placed into other groups. One advantage of groups is that you will be able to send commands to the whole group.

Click on the bottom left "+" button and choose "Add a group":

[[http://dl.dropbox.com/u/7451919/Archipel%20Manual%20Arts/Screenshot%202011-05-20%20%C3%A0%2013.48.56.PNG]]

Then enter the name of your group:

[[http://dl.dropbox.com/u/7451919/Archipel%20Manual%20Arts/Screenshot%202011-05-20%20%C3%A0%2013.49.15.PNG]]


Finally you can put entities and other groups in it by drag and drop:

[[http://dl.dropbox.com/u/7451919/Archipel%20Manual%20Arts/Screenshot%202011-05-20%20%C3%A0%2013.50.08.PNG]]

> More to come...
