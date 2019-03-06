# meetsunil.conf

```bash
server {
  server_name www.meetsunil.com meetsunil.com;
  listen 80;
  rewrite ^(.*) https://meetsunil.com$1 permanent;
}

server {
  listen 443;
  server_name meetsunil.com;

  access_log /opt/nginx/logs/meetsunil/access.log;
  error_log /opt/nginx/logs/meetsunil/error.log;

  ssl on;
  ssl_certificate /etc/letsencrypt/live/meetsunil.com/fullchain.pem;
  ssl_certificate_key /etc/letsencrypt/live/meetsunil.com/privkey.pem;

  ssl_ciphers RC4:HIGH:!aNULL:!MD5;
  ssl_prefer_server_ciphers on;

  root /home/deployer/apps/sunil-portfolio/current/public;
  passenger_enabled on;
  passenger_ruby /usr/local/rvm/gems/ruby-2.6.1@sunil-portfolio/wrappers/ruby;

  client_max_body_size 4G;

  keepalive_timeout 5;

  # Location of our static files
  location ~*  \.(jpg|jpeg|png|gif|ico|css|js|woff)$ {
    valid_referers none blocked meetsunil.com *.meetsunil.com;
    if ($invalid_referer) {
        return 403;
    }
    expires 7d;
    add_header Cache-Control public;
  }
  if ($http_referer ~* (semalt.com)) {
     return 403;
  }

  if ($http_user_agent ~* LWP::Simple|BBBike|wget|msnbot|scrapbot) {
         return 403;
  }
}
```