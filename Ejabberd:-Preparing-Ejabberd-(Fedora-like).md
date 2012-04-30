![logo](http://archipelproject.org/wp-content/themes/ArchipelWPTemplate/img/archipel.png) ![fedora](http://dl.dropbox.com/u/75505198/archipel/fedora-logo.jpg)

Archipel needs ejabberd as XMPP server (at the moment only ejabberd supports sufficiently XMPP protocol for the needs of Archipel).

Here is the steps to sucessfully install Ejabberd to running on Fedora linux distribuition.

![xmpp-example.jpg](http://dl.dropbox.com/u/75505198/archipel/xmpp-example-fedora.jpg)

For more detail about architeture and concepts read [this](https://github.com/primalmotion/Archipel/wiki/Architecture-&-Concepts) page.

## Install Ejabberd

If you're using Fedora, ejabberd is part of the standard repository. But if you are on CentOS/RHEL, you need first to add EPEL (Extra Packages for Enterprise Linux).

* http://fedoraproject.org/wiki/EPEL

Then install ejabberd:

```bash
    yum install ejabberd
```

## mod_admin_extra and ejabberd_xmlrpc

Archipel needs the following Ejabberd modules to get working:

* mod_admin_extra (should be shipped with ejabberd package)
* ejabberd_xmlrpc (this one is now optional)

**If you need to build them, do the following, otherwise, skip to next part.**

### Install erlang environment
You must get the erlang development environment

```bash
    yum install erlang-dev erlang-xmerl erlang-xmlrpc erlang-tools
```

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


## Configuration
When you are done, please continue to ejabberd configuration:

* [[Continue Ejabberd configuration|Ejabberd: Configuration]]