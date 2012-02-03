This page assumes you have a working installation of the EJabberd and Archipel Agent, as described in the [[Installation Manual]]. It will guide your first steps in Archipel GUI and will explains its basic operations.


## Connection to Archipel GUI

Enter the URL of the HTTP served directory where Archipel GUI is installed in your browser. After a small pre-loading phase, the connection prompt will open.

[[http://dl.dropbox.com/u/7451919/Archipel%20Manual%20Arts/Screenshot%202011-05-20%20%C3%A0%2014.22.02.PNG]]

And enter the following informations (all the fields must be filled):

* **Jabber ID**: your XMPP admin account, which must be like ```admin@your.fqdn.fr```
* **Password**: the password associated to the admin account
* **BOSH Service**: the BOSH URL of your XMPP server. If you use our sample conf for Ejabberd, it should be ```http://your.fqdn.fr:5280/http-bind```
* **Remember**: remember credentials (will connect automatically at next loading of Archipel)

> Basically your BOSH hostname is the same that the domain of your JID.

Then click on the connection button.

## General preferences

The user's preferences of Archipel are linked with a JID. This means that all information in the Preferences window will be stored into the XMPP account of the user and will be persistent over reload, browser or computer.

The Preferences window contains several tabs. One named "General" and several others. The other ones are dynamic modules preferences. To get more information about a module's user preferences, see its documentation (which doesn't exist yet :)).

To access preferences, Select the "Archipel" menu and "Preferences".

[[http://dl.dropbox.com/u/7451919/Archipel%20Manual%20Arts/Screenshot%202011-05-20%20%C3%A0%2014.48.55.PNG]]

> You may also type ```CMD + ,``` on a Mac, or ```CTRL + ,``` to open this panel


It will open the Preferences window:

[[http://dl.dropbox.com/u/7451919/Archipel%20Manual%20Arts/Screenshot%202011-05-20%20%C3%A0%2014.49.08.PNG]]


### Description of the General options

 * **Welcome page URL**: The URL of the page that will be displayed when no entity is selected
 * **Module loading delay time**: The time to wait before actually loading a module when an entity is selected.
 * **BOSH Resource**: The XMPP ressource to use. It can be whatever you want. Just keep in mind that a JID cannot be connect several times with the same resource.
 * **Language**: The language of the user interface (need to reload of the application)
 * **Use animation**: Use eye candy animations
 * **XMPP Monitoring**: Enable the traffic LED activity (it decreases performances)
 * **Updates**: If checked, Archipel will search for new versions at connexion
 * **Display welcome message**: Open the first connexion window
 * **Debug level**: Set the level of the log. All logs are printed in Javascript console of your browser.

The _Reset button_ resets all the custom preferences and reuse factory ones.


## Adding your hypervisor

To communicate with Archipel agents, you need to add them in your roster (list of contacts). This is the exact same system you would use with your GMail account when you want to communicate with someone.
You must ask the hypervisor for a _subscription request_. Then hypervisor is you are granted to talk with it and if yes, it will ask you as friend too.

To add your hypervisor, click on the bottom left "+" button and select "Add a contact".

[[http://dl.dropbox.com/u/7451919/Archipel%20Manual%20Arts/Screenshot%202011-05-20%20%C3%A0%2013.44.58.PNG]]


Enter the JID of your hypervisor. It should be ```myfqdn@myfqdn```. You also can choose to name it. This name is just the nickname you want to use in your own roster. It is not visible by others. If you leave this field blank, The actual name of the hypervisor will be used. You will be able to change this later.

> Note: the account is in general account@jabberserver where account is the value set in archipel.conf for ```hypervisor_xmpp_jid```.

[[http://dl.dropbox.com/u/7451919/Archipel%20Manual%20Arts/Screenshot%202011-05-20%20%C3%A0%2013.45.49.PNG]]

Then your hypervisor will be added to your roster.


## Creating a virtual machine

In Archipel, virtual machines are XMPP entities, just like the hypervisors. They have their own JID and own roster. In order to create a virtual machine, you have to ask one hypervisor to do it for you. Then the virtual machine will be created, and it will ask you a _subscription request_ when it will be ready.

Select your hypervisor from your roster then select the tab named "Virtual Machines":

[[http://dl.dropbox.com/u/7451919/Archipel%20Manual%20Arts/Screenshot%202011-05-20%20%C3%A0%2014.07.24.PNG]]

Click on the bottom "+" button, and enter the name of the virtual machine. This is name **cannot be changed**. You will be able to change the display name (nickname) but never the name. If you leave this field blank, Archipel will pick up a random name, from the list of named asteroids in solar system.

[[http://dl.dropbox.com/u/7451919/Archipel%20Manual%20Arts/Screenshot%202011-05-20%20%C3%A0%2013.46.35.PNG]]

Once the virtual machine has been initialized, you must answer to its _subscription request_:

[[http://dl.dropbox.com/u/7451919/Archipel%20Manual%20Arts/Screenshot%202011-05-20%20%C3%A0%2013.47.52.PNG]]

Then the virtual machine will appear in your roster in a _Not defined_ status. The virtual machine is now ready to be configured.

## Creating a group

You can sort entities in groups. Groups can also be placed into others groups. One advantage of groups is that you will be able to send commands to the whole group.

Click on the bottom left "+" button and choose "Add a group":

[[http://dl.dropbox.com/u/7451919/Archipel%20Manual%20Arts/Screenshot%202011-05-20%20%C3%A0%2013.48.56.PNG]]

Then enter the name of your group:

[[http://dl.dropbox.com/u/7451919/Archipel%20Manual%20Arts/Screenshot%202011-05-20%20%C3%A0%2013.49.15.PNG]]


Finally you can put entities and other groups in it by drag and drop:

[[http://dl.dropbox.com/u/7451919/Archipel%20Manual%20Arts/Screenshot%202011-05-20%20%C3%A0%2013.50.08.PNG]]


## Renaming entities

You can't change the real name of an entity once it has been created. But you can set a nickname for each entities. It will only be visible by you.

Select the entity you want to change the nickname. It will display the properties view at the bottom of the roster (if not, click on the bottom left arrow button in the roster's button bar). Then select the name, and change it. Type enter to validate your change:

[[http://dl.dropbox.com/u/7451919/Archipel%20Manual%20Arts/Screenshot%202011-05-20%20%C3%A0%2013.48.31.PNG]]

> More to come...
