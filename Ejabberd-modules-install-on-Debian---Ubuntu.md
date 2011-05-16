## install environment
Install needed packages:

    # aptitude install ejabberd subversion erlang-dev erlang-xmerl build-essential erlang-tools


## Build erlang-xmlrpc

This library is not packaged by Debian. So do their job:

    # cd /usr/local/src
    # wget http://ejabberd.jabber.ru/files/contributions/xmlrpc-1.13-ipr2.tgz
    # tar -xzf xmlrpc-1.13-ipr2.tgz
    # cd xmlrpc-1.13/src
    # vi Makefile

Replace to line in the Makefile:

* ```XMERL_PATH=../../xmerl``` by ```XMERL_PATH=/usr/lib/erlang/lib/xmerl-1.2.5``` (1.2.3 if you use Ubuntu Maverick)
* ```$(XMERL_PATH)/inc``` by ```$(XMERL_PATH)/include```.

Then:

    # make

Then copy the lib in the erlang lib folder:

    # cd /usr/local/src
    # cp -a xmlrpc-1.13 /usr/lib/erlang/lib/


## Get Ejabberd modules repo

Then checkout the entire ejabberd modules repository


### checkout

Get the entire ejabberd-module repo:

    # cd /usr/local/src
    # svn checkout http://svn.process-one.net/ejabberd-modules/


### ejabberd_xmlrpc

Compile the ebin for the ejabberd_xmlrpc module:

    # cd /usr/local/src/ejabberd-modules/ejabberd_xmlrpc/trunk
    # ./build.sh
    # cp ebin/ejabberd_xmlrpc.beam /usr/lib/ejabberd/ebin/


### mod_admin_extra

Compile the ebin for the mod_admin_extra module:

    # cd /usr/local/src/ejabberd-modules/mod_admin_extra/trunk/
    # ./build.sh
    # cp ebin/mod_admin_extra.beam /usr/lib/ejabberd/ebin/


## Continue configuration

then [[go back to the previous page to get the ejabberd.cfg sample | Ejabberd-configuration-sample]]