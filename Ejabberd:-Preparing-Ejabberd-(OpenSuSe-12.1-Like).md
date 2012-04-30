![logo](http://archipelproject.org/wp-content/themes/ArchipelWPTemplate/img/archipel.png) ![opensuse](http://dl.dropbox.com/u/51607851/Archipel/suse-logo.png)

Archipel needs ejabberd as XMPP server (at the moment only ejabberd supports sufficiently XMPP protocol for the needs of Archipel).

Here is the steps to sucessfully install Ejabberd to running on OpenSuSe 12.1 linux distribuition.

![xmpp-example.jpg](http://dl.dropbox.com/u/75505198/archipel/xmpp-example.jpg)

For more detail about architeture and concepts read [this](https://github.com/primalmotion/Archipel/wiki/Architecture-&-Concepts) page.

# Installing ejabberd from Public OpenSuSe 12.1 Repositories.

You will need to install 2 addtional repositories to your Yast configuration Manager

![yast-repo](http://dl.dropbox.com/u/51607851/Archipel/archpell2.png)

Click on 'Add' Option

![yast](http://dl.dropbox.com/u/51607851/Archipel/yast3.png)

Click on "Next" ( Specify URL )

![yast](http://dl.dropbox.com/u/51607851/Archipel/yast4.png)

## To install 'ERLANG' from Yast add this REPO:
http://download.opensuse.org/repositories/Education/openSUSE_12.1/

## To install 'ejabberd' add this REPO:

http://download.opensuse.org/repositories/server:/messaging/openSUSE_12.1/

Ok your repos has benn added !

![Repos](http://dl.dropbox.com/u/51607851/Archipel/archpell1.png)

## Simple Use Yast to mark and install ejabberd, erlang


## Apply the extra mods on ejabberd ( see the installation FAQ )

NOTE: Ejabberd from OpenSUSE 12.1 repo that you added already comes with the extra modules need to archipel communication.

If you want to compile, follow...

Fisrt install 'subversion' from Yast

## mod_admin_extra and ejabberd_xmlrpc

Archipel needs the following Ejabberd modules to get working:

From the repo ejabberd already come with this two modules, is not need to compile, but if you need follow:

* mod_admin_extra (should be shipped with ejabberd package)
* ejabberd_xmlrpc (this one is now optional)

**If you need to build them, do the following, otherwise, skip to next part.**

### Fetch the soucres
Get the **entire** ejabberd-module repo:

```bash
    cd /usr/local/src
    svn checkout http://svn.process-one.net/ejabberd-modules/
```

#### Building and installing ejabberd_xmlrpc

> **Build ejabberd-xmlrpc module is now completely optional. More will be described in Installation Manual.**

Compile the ebin for the ejabberd_xmlrpc module:

```bash
    cd /usr/local/src/ejabberd-modules/ejabberd_xmlrpc/trunk
    ./build.sh
    cp ebin/ejabberd_xmlrpc.beam /usr/lib/ejabberd/ebin/
```

> You may have some warnings like ```Recompile: gen_mod,  gen_mod.erl:176: Warning: the regexp module is deprecated (will be removed in R15A); use the re module instead.```. It's okay.


#### Building and install mod_admin_extra
> **mod_admin_extra should be included in the ejabberd package, so you certainly don't need to build it**

If for some reasons you need to compile mod_admin_extra, do the following:

Compile the ebin for the mod_admin_extra module:
```bash
    cd /usr/local/src/ejabberd-modules/mod_admin_extra/trunk
    ./build.sh
    cp ebin/mod_admin_extra.beam /usr/lib/ejabberd/ebin/
```

> You may have some warnings like ```Recompile: gen_mod,  gen_mod.erl:176: Warning: the regexp module is deprecated (will be removed in R15A); use the re module instead.```. It's okay.

## Create your self-signed certificate

Ejabberd from OpenSUSE 12.1 not have the server.pem or ejabberd.pem certificate file built-in.

On ejabberd configuration file, you need to set the certificate for service authentication...

On the link above have a nice and simple how-to to create certificate for ejabberd too.

http://devsec.org/info/ssl-cert.html

Go to 

root> /etc/ejabberd/ path  ( ejabberd.pem )

root> openssl genrsa -out /etc/ejabberd/ejabberd.pem 1024

root> openssl req -new -key /etc/ejabberd/ejabberd.pem -out /etc/ejabberd/ejabberd.csr

## apply permission

root> chown ejabberd:ejabberd  /etc/ejabberd/ejabberd.pem

## start your ejabberd server

root> service ejabberd start

## register your admin account

root> ejabberdctl register admin yourserver.domain.com password

## put ejabberd to autostart on boot

Open Yast in console and go to option System -> Runlevel Services, and mark ejabberd to start on boot.

## Configuration
When you are done, please continue to ejabberd configuration:

* [[Continue Ejabberd configuration|Ejabberd: Configuration]]