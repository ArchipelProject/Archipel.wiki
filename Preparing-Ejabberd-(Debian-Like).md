## Ejabberd modules

You need to install the two following Ejabberd modules to get Archipel working:

* mod_admin_extra
* ejabberd_xmlrpc **(this one is now optional)**

### Fetch the soucres
Get the **entire** ejabberd-module repo:
```bash
    cd /usr/local/src
    svn checkout http://svn.process-one.net/ejabberd-modules/
```

#### Debian-like distribution environment preparation 
If you are using Debian Squeeze or Ubuntu Maverick, Natty follow these steps:

##### Getting dependencies
Install needed packages:

```bash
    aptitude install ejabberd subversion erlang-dev erlang-xmerl build-essential erlang-tools
```

##### Build erlang-xmlrpc
> **Build ejabberd-xmlrpc module is now completely optional. More will be described in Installation Manual.**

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

Finally copy the lib in the erlang lib folder:

```bash
    cd /usr/local/src
    cp -a xmlrpc-1.13 /usr/lib/erlang/lib/
```

## Configuration
[[Continue Ejabberd configuration|Ejabberd configuration]]
