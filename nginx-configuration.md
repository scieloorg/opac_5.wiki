_Translation: Lilian Calò, 04-Mar-2024_
Update: Development team, 24-Set-2024

Back to [Table of Contents](https://github.com/scieloorg/opac_5/wiki/HOME-%E2%80%90-SciELO-Publishing-Platform-Guide)


## Configuring Nginx for OPAC 

Nginx configuration file, located in the opac_5/nginx/conf.d/opac.conf path:

```
upstream opac_br {
   least_conn;
   ip_hash;
   server opac_webapp_prod:8000;
}

server {
   listen 80;
   listen [::]:80;
   server_name opac.scielo.xxx;

   location / {
       proxy_set_header Host $host;
       proxy_set_header X-Forwarded-Proto $scheme;
       proxy_set_header X-Forwarded-Port $server_port;
       proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
       proxy_pass http://opac_br;
       proxy_http_version 1.1;
       proxy_read_timeout 900s;
       proxy_redirect      off;
       client_max_body_size       1000m;
       client_body_buffer_size     128k;
       allow all;
   }
   gzip on;
   access_log /var/log/nginx/opac-access.log;
   error_log /var/log/nginx/opac-error.log warn;
}
```

Change `opac.scielo.xxx` to your SciELO Website domain.

IMPORTANT: This configuration does not consider the SSL configuration.


## Configuring Nginx for Upload application

Nginx configuration file, located in the scms-upload/nginx/conf.d/upload.conf path:

```
upstream upload_up {
   least_conn;
   ip_hash;
   server upload_production_django:8000;
}

server {
   listen 80;
   listen [::]:80;
   server_name upload.scielo.xxx;

   location / {
       proxy_set_header Host $host;
       proxy_set_header X-Forwarded-Proto $scheme;
       proxy_set_header X-Forwarded-Port $server_port;
       proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
       proxy_pass http://upload_up;
       proxy_http_version 1.1;
       proxy_read_timeout 900s;
       proxy_redirect      off;
       client_max_body_size       1000m;
       client_body_buffer_size     128k;
       allow all;
   }
   gzip on;
   access_log /var/log/nginx/upload-access.log;
   error_log /var/log/nginx/upload-error.log warn;
}
```

Change `upload.scielo.xxx` to your SciELO Upload application domain. 

Back to [Table of Contents](https://github.com/scieloorg/opac_5/wiki/HOME-%E2%80%90-SciELO-Publishing-Platform-Guide)