# Enable HTTP

This steps are to enable full HTTP not just HTTP --> HTTPS redirect

edit `config/environments/production.rb` adding:
```
  config.force_ssl = false
```

edit `config/initializers/session_store.rb` changing `session_options[:secure]` from `true` to `false`
```
  session_options[:secure]   = false
```

edit `/etc/httpd/conf.d/manageiq-http.conf`

1. let `RewriteEngine` on:
```
RewriteEngine On
Options SymLinksIfOwnerMatch
```
2. disable rewrite to HTTPS commentiong out the lines:
```
# RewriteCond %{SERVER_PORT} !^443$
# RewriteRule ^.*$ https://%{SERVER_NAME}%{REQUEST_URI} [L,R]
```
2. enable HTTP virtualhost
```
<VirtualHost *:80>
  DocumentRoot /var/www/miq/vmdb/public
  Include conf.d/manageiq-redirects-ui
  Include conf.d/manageiq-redirects-ws
  Include conf.d/manageiq-redirects-websocket
  ProxyPreserveHost on
  <Location /assets/>
    Header unset ETag
    FileETag None
    ExpiresActive On
    ExpiresDefault "access plus 1 year"
  </Location>
  <Location /proxy_pages/>
    ErrorDocument 403 /error/noindex.html
    ErrorDocument 404 /error/noindex.html
  </Location>
</VirtualHost>
```

Restart `apache` and `evmserverd`

```
service httpd restart
service evmserverd restart
```

If testing in Google Chrome, REMOVE THE COOKIE. If you acccessed the web previously, Chrome remembers that the cookie was SSL-only and will not send it or change it when you revisit the page even though the server sends the cookie as not SSL-only. With Firefox you are ok.