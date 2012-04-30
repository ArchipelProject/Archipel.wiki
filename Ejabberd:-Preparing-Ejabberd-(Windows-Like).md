![XMPP](http://dl.dropbox.com/u/75505198/archipel/xmmp-on-windows.png)

Archipel needs ejabberd as XMPP server (at the moment only ejabberd supports sufficiently XMPP protocol for the needs of Archipel).

Here is the steps to sucessfully install Ejabberd to running on Windows Operating System.

![xmpp-example.jpg](http://dl.dropbox.com/u/75505198/archipel/xmpp-example-windows.jpg)

For more detail about architeture and concepts read [this](https://github.com/primalmotion/Archipel/wiki/Architecture-&-Concepts) page.

# Installing and configure Ejabberd XMPP Server from ProcessOne.

Now you can run a XMPP Server on Windows Hosts and have same funcionality of XMPP for Linux.

In this FAQ will do this tasks:

- Install ejabbed for Windows;
- Setup admin and password;
- Copy additional ejabberd modules for Windows requeried by Archipel 
- Setup the ejabberd configuration file;
- Access WebAdmin Ejabberd ( Browser Admin Interface );

## The Installation demo Enviroment

Keep in mind: Server IP address: **192.168.0.100** and  FQDN: **xmpp.deepco.com.br**

okay, lets go...

## Download Ejabberd for Windows on the Site from ProcessOne.

This package is provide by XMPP masters from ProcessOne Company.

Just download the package that runs on Windows XP/7/2000/2003/2008 version ( 32 bits and 64 bits )

http://www.process-one.net/en/news/article/new_ejabberd_windows_installer

Current version ( this FAQ ): ejabberd-2.1.10-windows-installer.exe

![installer](http://dl.dropbox.com/u/75505198/archipel/ejabberd-installer.png)

# Installation step-by-step

### Step 01

Selection your Language, (we recommend English).

![install1](http://dl.dropbox.com/u/75505198/archipel/installer1.png)

### Step 02

Just click 'Next'

![install2](http://dl.dropbox.com/u/75505198/archipel/install2.png)

### Step 03

Accept the term, and 'Next'

![install3](http://dl.dropbox.com/u/75505198/archipel/install3.png)

### Step 04

Set the path of installation, in our example we change to 'L:\ejabberd', click on 'Next'...

![install4](http://dl.dropbox.com/u/75505198/archipel/install4.png)

### Step 05

Set your XMPP Server domain, in this example we set the full FQDN of Server 'xmpp.deepco.com.br', and we put this address in the Windows hosts file ( c:\windows\system32\drivers\etc\hosts). You dont need to edit this file if you have the server address in your DNS Server already configured...

![hosts-file](http://dl.dropbox.com/u/75505198/archipel/hosts-file.png)

![install5](http://dl.dropbox.com/u/75505198/archipel/install5.png)

Click in 'Next' button...

### Step 06

Set your 'admin' yourname of XMPP Server ( ejabberd), click in 'NEXT'

![install6](http://dl.dropbox.com/u/75505198/archipel/install6.png)


### Step 07

Set the 'admin' password, click in 'NEXT'

![install7](http://dl.dropbox.com/u/75505198/archipel/install7.png)

### Step 08

On this Step just mark 'No' and click in 'Next' button.

( In this FAQ we dont see cluster configuration, but is perfectly possible to setup many XMPP Servers for fault tolerance with ejabberd for Windows, its a nice feature.)

![install8](http://dl.dropbox.com/u/75505198/archipel/install8.png)


### Step 09

Just click in 'Next' to start the copy of ejabberd files...

![install9](http://dl.dropbox.com/u/75505198/archipel/install9.png)

### Step 10

wait copy...

![install10](http://dl.dropbox.com/u/75505198/archipel/install10.png)

### Step 11

Just click 'Finish'

![install11](http://dl.dropbox.com/u/75505198/archipel/install11.png)

Now ejabberd is installed, but not started yet... You will need to copy and configure some files in the **Post Installation Section**

## Post Installation Section

### Group Icons and Foldes Structure

Before you start the system to test, keep in mind the folder structure of ejabberd on windows, on your UNC see the file structure:

![structure](http://dl.dropbox.com/u/75505198/archipel/structure.png)

And on the Windows Start Menu, the Program Group:

![group](http://dl.dropbox.com/u/75505198/archipel/group-icons.png)

### Copying Extra Ejabberd Modules for Windows

If you are curious and saw the Linux FAQ for Archipel Ejabberd configuration, you knew the Archipel Gui need two additional modules to right communicate with XMPP Server.

There are:

- [mod_admin_extra](http://dl.dropbox.com/u/75505198/archipel/mod_admin_extra.beam) ( right click and save )
- [ejabberd_xmlrpc](http://dl.dropbox.com/u/75505198/archipel/ejabberd_xmlrpc.beam) ( right click and save )

Just click on the name of module upstairs and put on 'bin' folder.

![modules](http://dl.dropbox.com/u/75505198/archipel/modules.png)

If you want to build the extra modules from the source you can download from [ProcessOne](https://svn.process-one.net/ejabberd-modules/) SVN ( https://svn.process-one.net/ejabberd-modules/ )

### Replacing Ejabberd Configuration File

![conf](http://dl.dropbox.com/u/75505198/archipel/ejabberd-conf.png)

Backup the original ejabberd.cfg file, replace the file with this content example:

[ejabberd.cfg](http://dl.dropbox.com/u/75505198/archipel/ejabberd.cfg)

Open the file on your favorite text editor ( like [notepad++](http://www.google.com.br/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&sqi=2&ved=0CDsQFjAA&url=http%3A%2F%2Fnotepad-plus-plus.org%2F&ei=mF2aT9_YCI2K8QSZgrnsDg&usg=AFQjCNH20Y39KL3umNlz40yN398ALm0wKg)) 

and see the instructions inside the file;

Basically you will need to change the FQDN and the appointment of certificate file 'server.pem'.

![edit](http://dl.dropbox.com/u/75505198/archipel/edit-conf.png)

## Starting Ejabberd XMPP Server

Now from the Windows Program Group, start the server.

![start](http://dl.dropbox.com/u/75505198/archipel/start.png)

Your default browser will be opend with the sucessfully status page.

![start-browser](http://dl.dropbox.com/u/75505198/archipel/start-browser.png)

## Browser Admin Interface

Ejabberd XMPP Server from ProcessOne comes with a nice admin interface.

Click on the link '**admin interface**'

Login as admin, but remember to put admin@FQDN

![admin-login](http://dl.dropbox.com/u/75505198/archipel/admin-login.png)

As you can see you have the webadmin to control your XMPP Server

![web-view](http://dl.dropbox.com/u/75505198/archipel/web-ejabberd.png)

## Test your installation

Now open your browser and go to url 

http://app.archipelproject.org  ( If you preffer you can download and [Install Client](https://github.com/primalmotion/Archipel/wiki/Installation%3A-Client) on your own webServer like apache or iis. )

Enter your admin and password with format above... ( adjust addresses to your enviroment)

![app-archipel](http://dl.dropbox.com/u/75505198/archipel/app-archipel.png)

Now its time to prepare your Hypervisor nodes with Archipel Agents to communicate with your new XMPP Server. (See Archipel Agent FAQs );


[Continue to Archipel Installation](https://github.com/primalmotion/Archipel/wiki/Installation-manual)

