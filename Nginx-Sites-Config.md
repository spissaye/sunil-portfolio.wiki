# meetsunil.conf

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
  ssl_certificate /etc/nginx/ssl/press31_com.pem;
  ssl_certificate_key /etc/nginx/ssl/press31_com.key;

  ssl_ciphers RC4:HIGH:!aNULL:!MD5;
  ssl_prefer_server_ciphers on;

  root /home/deployer/apps/press31/current/public;
  passenger_enabled on;
  passenger_ruby /usr/local/rvm/gems/ruby-2.1.0@press31/wrappers/ruby;

  client_max_body_size 4G;

  keepalive_timeout 5;

  location ~ /kabeera/thelosthomes(.*)?$ {
    return 301 /thelosthomes$1?$args;
  }

 location ~ /kabeera/sfs-startup-toons(.*)?$ {
   return 301 /sfs-startup-toons$1?$args;
  }

  # Location of our static files
  location ~*  \.(jpg|jpeg|png|gif|ico|css|js|woff)$ {
    valid_referers none blocked press31.com *.press31.com;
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