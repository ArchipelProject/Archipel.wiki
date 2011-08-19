# Installation

You need to install ejabberd, mod_admin_extra (module ejabberd_xmlrcp is now optional. If you don't know you need it, you don't)

## Repositories

If you're using Fedora, ejabberd is part of the standard repository. But if you are on CentOS/RHEL, you need first to add EPEL (Extra Packages for Enterprise Linux).

* http://fedoraproject.org/wiki/EPEL

Then install ejabberd:

```bash
    yum install ejabberd
```

## mod_admin_extra and ejabberd_xmlrpc

> **Build ejabberd-xmlrpc module is now completely optional. More will be described in Installation Manual.**
 
> **You also shouldn't need to build mod_admin_extra as it is shipped with ejabberd**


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

### Building and install ejabberd_xmlrpc

Compile the ebin for the ejabberd_xmlrpc module:

```bash
    cd /usr/local/src/ejabberd-modules/ejabberd_xmlrpc/trunk
    ./build.sh
    cp ebin/ejabberd_xmlrpc.beam /usr/lib/ejabberd/ebin/
```

### Building and install mod_admin_extra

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

* [[Continue Ejabberd configuration|Ejabberd configuration]]
