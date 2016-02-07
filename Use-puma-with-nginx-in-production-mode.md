## Start puma via command line

`RAILS_ENV=production puma -C config/puma.rb`

## Nginx configuration example

```
# Here assume your app is /apps/wechat-starter

upstream puma {
  server unix:/apps/wechat-starter/shared/sockets/puma.sock;
}

server {
  listen 80;
  server_name m.goofansu.com;

  location ~ ^/assets/ {
    root /apps/wechat-starter/public;
    gzip_static on;
    expires max;
    add_header Cache-Control public;
  }

  try_files $uri @puma;
  location @puma {
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header Host $http_host;
    proxy_redirect off;
    proxy_pass http://puma;
  }
}
```