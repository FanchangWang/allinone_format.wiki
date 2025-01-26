
## nginx 配置
```nginx
server {
    listen 443 ssl; # 改成你域名想开放的端口， 不用 https 就把 ssl 删除掉
    server_name tv.domain.com; # 改成你自己的域名

    ssl_certificate /path/to/your/certificate.pem; # 用 https 就配置成你自己的，不用就删除
    ssl_certificate_key /path/to/your/private.key; # 用 https 就配置成你自己的，不用就删除

    location / {
        proxy_pass http://192.168.31.10:35455; # allinone 的内网 ip 跟端口
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Port $server_port;
    }

    location /format/ { # /format/ 路径随便你自己定，改的话下面一行的 format 要改成一样的
        rewrite ^/format/(.*)$ /$1 break; # allinone_format 的内网 ip 跟端口
        proxy_pass http://192.168.31.10:35456;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Port $server_port;
    }
}

```

##  `allinone_format` 配置后台地址
浏览器打开: `https://tv.domain.com/format/`

## allinone tv.m3u 订阅源
填写：`http://192.168.31.10:35455/tv.m3u?url=https://tv.domain.com`

## 基础配置中allinone_format 反向代理域名配置
填写：`https://tv.domain.com/format`
