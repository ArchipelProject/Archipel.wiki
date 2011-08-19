## Installation

Archipel is reported as working on Fedora 13, 14, 15 and CentOS 6.

### Repositories

If you're using Fedora, ejabberd is part of the standard repository. But if you are on CentOS/RHEL, you need first to add EPEL (Extra Packages for Enterprise Linux).

http://fedoraproject.org/wiki/EPEL

Then install ejabberd:

```bash
    yum install ejabberd
```

### Optional module ejabberd_xmlrpc

> **Build ejabberd-xmlrpc module is now completely optional. More will be described in Installation Manual.**

The module mod_admin_extra is already in the default installation package, but xmlrpc is not. Follow these instructions to install it if necessary :

You must get the erlang development environment

```bash
    yum install erlang-dev erlang-xmerl erlang-xmlrpc erlang-tools
```

#### Fetch the soucres
Get the **entire** ejabberd-module repo:

```bash
    cd /usr/local/src
    svn checkout http://svn.process-one.net/ejabberd-modules/
```

#### Building and install ejabberd_xmlrpc

Compile the ebin for the ejabberd_xmlrpc module:

```bash
    cd /usr/local/src/ejabberd-modules/ejabberd_xmlrpc/trunk
    ./build.sh
    cp ebin/ejabberd_xmlrpc.beam /usr/lib/ejabberd/ebin/
```

> You may have some warnings like ```Recompile: gen_mod,  gen_mod.erl:176: Warning: the regexp module is deprecated (will be removed in R15A); use the re module instead.```. It's okay.

## Configuration
[[Continue Ejabberd configuration|Ejabberd configuration]]
