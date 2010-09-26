# XMPP Server configuration

This example assumes that you have a valid installation of ejabberd.

## ejabberd.cfg

You need to add some entries in the ejabberd configuration file 

* The most interesting part are the mod http_bind:

        {modules, [
                [...]
                {mod_http_bind,[{max_inactivity, 3600}]},
                [...]
            ]}

This activates the http-bind module and allow 1h hour of idle session. This avoid to be disconnected after 30 seconds if user change tab in browser or whatever.

* http-bind module configuration

        {listen,
            [...]
            {5280, ejabberd_http, [
                                    {request_handlers, [
                                    {["http-bind"], mod_http_bind}
                                ]},
                                captcha,
                                http_bind,
                                http_poll,
                                web_admin
            ]},
            [...]
        ]}

* Online registration :

    {access, register, [{allow, all}]}.

* Complete file

You can find a comlete ejabberd.cfg file [[ejabberd.cfg|here]]


## Apache HTTPD

In order to be able to communicate with XMPP server with Ajax (crossdomain communication), you'll need a proxy in order to serve 

* http://xmpp-server:5280/http-bind.

To do that, you'll need something like nginx with the following configuration (HTTPD example) :

    <VirtualHost *>
        ServerName Archipel
        DocumentRoot "/A/Path/To/Archipel/Directory"
        
        ProxyRequests Off
        <Proxy *>
            Order deny,allow
            Allow from all
        </Proxy>
        
        ProxyPass /http-bind http://xmpp-server:5280/http-bind
        ProxyPassReverse /http-bind http://xmpp-server:5280/http-bind
    
    </VirtualHost>
