This is the steps to sucessfully install **Archipel **to Running on OpenSuSe 12.1 linux distribuition.

You can  use SuSe Studio to Build your Archipel Linux Distribuition and share.

# Installing ejabberd from Public OpenSuSe 12.1 Repositories.

## To install **ERLANG **from Yast add this REPO:

http://download.opensuse.org/repositories/Education/openSUSE_12.1/

TO install **ejabberd  **add this REPO:

http://download.opensuse.org/repositories/server:/messaging/openSUSE_12.1/

Create your self-signed certificates to /etc/ejabberd/ path  ( ejabberd.pem )

root> openssl genrsa -out /etc/ejabberd/ejabberd.pem 1024
root> openssl req -new -key /etc/ejabberd/ejabberd.pem -out /etc/ejabberd/ejabberd.csr

## apply permission

root> chown ejabberd:ejabberd  ejabberd.pem

Apply the extra mods on ejabberd ( see the installation FAQ )

## register your admin account

root> ejabberdctl register admin yourserver.domain.com password

start your ejabberd server

root> service ejabberd start

## put ejabberd to autostart on boot

root> chkconfig ejabberd on