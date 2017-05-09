# Load Balancing ManageIQ UI Classic 

You need at least the "Fine" release. Fixes have been done to
* use relative URLs (w/o that you don't get past the login page),
* to properly use `X_FORWARDED*` HTTP headers to calculate values for the CSP headers (notifications and remote consoles will not work w/o this)

Disclaimer: these configs do not verify SSL and that should never be done in production. Please, make sure that you properly setup SSL certificates before going to production.

## ManageIQ setup

To setup the 2nd, 3rd appliance I did:
```
cd  /var/www/miq/vmdb/
rm -f REGION
rm -f config/database.yml
rm -rf $APPLIANCE_PG_DATA/*
```

and then
```
appliance_console_cli --hostname 192.168.122.16 --dbname vmdb_production --username root --password smartvm --fetch-key 192.168.122.16 -a smartvm
```


## ManageIQ configuration changes

You need to configure the `:mem_cache_store` seen in `config/initializers/session_store.rb`.

Can be done in `config/settings.yml` via the line
`:session_store: cache`.

This is the default, but it is important NOT to use the `:active_record_store` (sql) as you need memcache anyway.
See issue: https://github.com/ManageIQ/manageiq/issues/14882

Next you need to configure a shared Memcache server.
That can be done in `config/settings.yml`
```
:session:
  :memcache_server: 192.168.122.16:11211
  :memcache_server_opts: "-l 0.0.0.0 -I 1M"
```
(The `memcache_server_opts` line is needed on the server running the memcached, the `memcache_server` is needed on all the other servers.)

The server must listen on a public interface and the port (11211) must be open in the firewall.

## Basic Apache mod_proxy_balance config

At least Apache HTTPD 2.4.5 is required.

`conf.d/proxy_host.conf`
```
  # turning off SSL certificate checking for experiments
  SSLProxyEngine on
  SSLProxyVerify none
  SSLProxyCheckPeerCN off
  SSLProxyCheckPeerName off
  SSLProxyCheckPeerExpire off

  BalancerGrowth 5

  ProxyRequests off
  ProxyPreserveHost on

  # normal ssh requests
  <Proxy balancer://cloudforms>
      BalancerMember https://192.168.122.81:443 ping=60 timeout=300 disablereuse=On
      BalancerMember https://192.168.122.211:443 ping=60 timeout=300 disablereuse=On
  </Proxy>

  # separate proxy for websocket (notifications and remote consoles)
  <Proxy balancer://cloudforms_ws>
      BalancerMember wss://192.168.122.81:443 ping=60 timeout=300 disablereuse=On
      BalancerMember wss://192.168.122.211:443 ping=60 timeout=300 disablereuse=On
  </Proxy>

  AllowEncodedSlashes NoDecode

  ProxyPass /ws balancer://cloudforms_ws/ws
  ProxyPassReverse /ws balancer://cloudforms_ws/ws

  ProxyPass / balancer://cloudforms/ nocanon
  ProxyPassReverse / balancer://cloudforms/

```

## HA proxy configuration (work in progress)

At least HAproxy 1.5.x is needed.

```
defaults
    mode                    http
    log                     global
    option                  httplog
    option                  dontlognull
    option http-server-close
    option forwardfor       except 127.0.0.0/8
    option                  redispatch
    retries                 3
    timeout http-request    10s
    timeout queue           1m
    timeout connect         10s
    timeout client          1m
    timeout server          1m
    timeout http-keep-alive 10s
    timeout check           10s
    maxconn                 3000

frontend main
    bind *:5000 ssl crt /etc/ssl/certs/dummy.crt
    default_backend             app
    reqadd X-Forwarded-Proto:\ https

backend app
    balance     roundrobin
    server  app1 192.168.122.81:443 check ssl verify none
    server  app1 192.168.122.211:443 check ssl verify none

```