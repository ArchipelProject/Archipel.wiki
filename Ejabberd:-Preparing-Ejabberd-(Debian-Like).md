![logo](http://archipelproject.org/wp-content/themes/ArchipelWPTemplate/img/archipel.png) ![debian](http://dl.dropbox.com/u/75505198/archipel/debian-logo.jpg)

Archipel needs ejabberd as XMPP server (at the moment only ejabberd supports sufficiently XMPP protocol for the needs of Archipel).

Here is the steps to sucessfully install Ejabberd to running on debian (yes ubuntu is debian) linux distribuition.

![xmpp-example.jpg](http://dl.dropbox.com/u/75505198/archipel/xmpp-example-debian.jpg)

For more detail about architeture and concepts read [this](https://github.com/primalmotion/Archipel/wiki/Architecture-&-Concepts) page.

## Install ejabberd



Install ejabberd from the repositories:

```bash
    aptitude install ejabberd
```

> Note you need at least a version equal of greater than 2.1.6. If your distribution doesn't provide sufficient version, change your distribution. (or more likely, find somewhere over the internet a correct deb package)

## mod_admin_extra and ejabberd_xmlrpc

Archipel needs the following Ejabberd modules to get working:

* mod_admin_extra (should be shipped with ejabberd package)
* ejabberd_xmlrpc (this one is now optional)

**If you need to build them, do the following, otherwise, skip to next part.**


### Install erlang environment
You must get the erlang development environment

```bash
    aptitude install subversion erlang-dev erlang-xmerl build-essential erlang-tools
```

### Fetch the soucres

Get the **entire** ejabberd-module repo:

```bash
    cd /usr/local/src
    svn checkout http://svn.process-one.net/ejabberd-modules/
```

#### Building and installing erlang-xmlrpc
> **Build ejabberd-xmlrpc module is now completely optional. More will be described in Installation Manual.**

#### Erlang xmlrpc library
This library is not packaged by Debian. So do their job:

```bash
    cd /usr/local/src
    wget http://ejabberd.jabber.ru/files/contributions/xmlrpc-1.13-ipr2.tgz
    tar -xzf xmlrpc-1.13-ipr2.tgz
    cd xmlrpc-1.13/src
    vi Makefile
```

Replace to line in the Makefile:

* ```XMERL_PATH=../../xmerl``` by ```XMERL_PATH=/usr/lib/erlang/lib/xmerl-1.2.5``` (1.2.3 if you use Ubuntu Maverick)
* ```$(XMERL_PATH)/inc``` by ```$(XMERL_PATH)/include```.

Then:

```bash
    make
```

Finally, copy the lib in the erlang lib folder:

```bash
    cd /usr/local/src
    cp -a xmlrpc-1.13 /usr/lib/erlang/lib/
```

#### Building the actual ejabberd_xmlrpc module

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