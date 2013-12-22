In the latest revision of Archipel, StropheCappuccino has now support for WebSocket to connect to XMPP. This makes Archipel client incredibly fast and can be used instead of the slow BOSH system that is used by default. This manual will explain how to setup web socket capable ejabberd server.

## Use Ejabberd module
> I tried, but this is not working yet for some reasons

## Use node-xmpp-bosh
[node-xmpp-bosh](https://github.com/dhruvbird/node-xmpp-bosh) is a BOSH proxy that supports web socket. It is fast and pretty stable. 

### Update ejabberd.cfg

First of all you need to update ejabberd.cfg in order to remove the BOSH listener. To do so, comment out this portion:

```erlang
  %%{5280, ejabberd_http, [
  %%           http_bind,
  %%           http_poll,
  %%           web_admin
  %%             ]}
```

> you can also change the port to something else if you like

Then restart ejabberd:

```bash
ejabberdctl restart
```

### Install Node.js

You will obviously need to install Node.js. [Please follow these instructions](https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager) according to your distributions:

Then, you will need several NPM packages and stuff:

```bash
yum install expat-devel
npm install ltx underscore log4js eventpipe node-expat dns-srv tav ws node-lumberjack node-uuid ejs
```

> if you have some errors, just read them carefully, you mostly miss some development packages


### Install node-xmpp-bosh

Clone the source somewhere:

```bash
cd /usr/local/src
git clone https://github.com/dhruvbird/node-xmpp-bosh.git
cd node-xmpp-bosh
```

### Start node-xmpp-bosh

```bash
cd /usr/local/src/node-xmpp-bosh
./run-server.js

+----------------------------------------------------------------------------------------------------------------+
| Starting BOSH server 'v0.6.2' on 'http://0.0.0.0:5280/http-bind/' at 'Thu Sep 06 2012 09:12:13 GMT-0400 (EDT)' |
+----------------------------------------------------------------------------------------------------------------+
+-------------------------------------------------------------------------------------------------------+
| Starting WEBSOCKET server 'v0.6.2' on ws://0.0.0.0:5280' at 'Thu Sep 06 2012 09:12:13 GMT-0400 (EDT)' |
+-------------------------------------------------------------------------------------------------------+
```

## Connect using WebSocket with Archipel.

Be sure you are using the latest master. Then for the BOSH service, instead of using `http://fqdn:5280/http-bind`, use `ws://fqdn:5280`

Voilà!