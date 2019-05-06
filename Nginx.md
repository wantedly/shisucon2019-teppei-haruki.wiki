
### 秘伝のタレ

```nginx
user www-data;
worker_processes auto;
worker_rlimit_nofile 100000;
pid /run/nginx.pid;

events {
  worker_connections 4096;
  multi_accept on;
  use epoll;
}

http {
  include mime.types;
  include koi-win;
  default_type application/octet-stream;

  sendfile on;
  tcp_nopush on;
  tcp_nodelay on;

  client_max_body_size 100M;

  client_header_timeout 10;
  client_body_timeout 10;

  gzip on;
  gzip_vary on;
  gzip_types
    text/plain
    text/css
    text/js
    text/xml
    text/javascript
    application/javascript
    application/x-javascript
    application/json
    application/xml
    application/xml+rss;
  gzip_proxied any;
  gzip_disable "msie6";
  gzip_min_length 1024;
  ## SET gzip_comp_level 1, when bottlenecked nginx CPU
  gzip_comp_level 6;

  open_file_cache max=100 inactive=20s;

  open_file_cache_valid 30s;
  open_file_cache_min_uses 2;
  open_file_cache_errors on;

  server_tokens off;

  log_format with_time '$remote_addr - $remote_user [$time_local] '
                       '"$request" $status $body_bytes_sent '
                       '"$http_referer" "$http_user_agent" $request_time';

  access_log /var/log/nginx/access.log with_time;

  #timeout系
  # types_hash_max_size typeのhashテーブルのサイズをきめる．デフォルトは1024
  types_hash_max_size 2048;

  keepalive_timeout 65;
  keepalive_requests 10000;

  ## For SSL
  # ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
  # ssl_ciphers 'EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH';
  # ssl_session_cache    shared:SSL:10m;
  # ssl_session_timeout  10m;
  # ssl_dhparam /etc/ssl/certs/dhparam.pem;

  upstream app {
    ## 5000 or 8000?
    server 127.0.0.1:5000;
  }

  server {
    listen 80 default_server;
    listen [::]:80 default_server;
    server_name isucon.example.com;

    client_max_body_size 20M;

    ## Please change root dir
    root /home/isucon/isubata/webapp/public;

    location /favicon.ico { }
    location /fonts/ {
      expires   max;
      add_header Pragma public;
      add_header Cache-Control "public, must-revalidate, proxy-revalidate";
      etag off;
    }
    location /js/ {
      expires   max;
      add_header Pragma public;
      add_header Cache-Control "public, must-revalidate, proxy-revalidate";
      etag off;
    }
    location /css/ {
      expires   max;
      add_header Pragma public;
      add_header Cache-Control "public, must-revalidate, proxy-revalidate";
      etag off;
    }
    ## images or img or icons?
    location /images/ {
      try_files $uri @app;
      expires   max;
      add_header Pragma public;
      add_header Cache-Control "public, must-revalidate, proxy-revalidate";
      etag off;
    }

    location / {
      try_files $uri @app;
    }

    location @app {
      proxy_set_header Host $host;
      proxy_set_header X-Real-IP $remote_addr;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_http_version 1.1;
      proxy_set_header Connection "";
      proxy_pass http://app;
    }
  }
}
```

### 静的ファイルを304で返したい

```nginx
location /css/ { 
  ...
  expires   max;
  add_header Pragma public;
  add_header Cache-Control "public, must-revalidate, proxy-revalidate";
  etag off;
}

location /icons/ {
  try_files $uri @icon_app;
  expires   max;
  add_header Pragma public;
  add_header Cache-Control "public, must-revalidate, proxy-revalidate";
  etag off;
}
```

### 事前にgzipしたファイルを配信したい

```nginx
location /css/ { 
  ...
  gunzip on;
  gzip_static always;
}
```

### HTTP methodで処理を分岐させたい

```nginx
location /profile {
  if ($request_method ~ ^(POST)$ ) {
    proxy_pass http://icon_app;
  }

  try_files $uri @app;
}
```

### アプリケーションをロードバランシングしたい

```nginx
upstream app {
  server 127.0.0.1:5000;
  server 52.198.166.230:5000;
  server 54.238.200.140:5000;
}
```