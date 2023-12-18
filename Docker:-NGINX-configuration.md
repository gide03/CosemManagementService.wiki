# Configure NGINX
We using nginx to reverse proxy to our server: mongodb (port 27017), backend (port 5000), frontend (port 3000). The server could be receive 20MB data when there is file attached on XML import.

Go to nginx configuration inside the docker image. It usually in `/etc/nginx/nginx.conf`. You can edit the configuration file through visual studio code with docker extension. 

``` Text
server {
    listen       80;
    listen  [::]:80;
    server_name  localhost;

    #access_log  /var/log/nginx/host.access.log  main;
    client_max_body_size 20M;

    location / {
        proxy_pass http://10.23.40.185:3000/;
    }

    location /api/ {
        proxy_pass http://10.23.40.185:5000/;
    }


    #error_page  404              /404.html;

    # redirect server error pages to the static page /50x.html
    #
    error_page   500 502 503 504  /50x.html;
    location = /50x.html {
        root   /usr/share/nginx/html;
    }

    # proxy the PHP scripts to Apache listening on 127.0.0.1:80
    #
    #location ~ \.php$ {
    #    proxy_pass   http://127.0.0.1;
    #}

    # pass the PHP scripts to FastCGI server listening on 127.0.0.1:9000
    #
    #location ~ \.php$ {
    #    root           html;
    #    fastcgi_pass   127.0.0.1:9000;
    #    fastcgi_index  index.php;
    #    fastcgi_param  SCRIPT_FILENAME  /scripts$fastcgi_script_name;
    #    include        fastcgi_params;
    #}

    # deny access to .htaccess files, if Apache's document root
    # concurs with nginx's one
    #
    #location ~ /\.ht {
    #    deny  all;
    #}
}

```