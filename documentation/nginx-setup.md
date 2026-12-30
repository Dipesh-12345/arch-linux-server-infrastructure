# Nginx setup

Nginx served the EcoGoods demonstration page and acted as a reverse proxy for phpMyAdmin.

See `../configuration/nginx/default.conf.example`. Adapt the upstream service name and URL path to your Docker network and application.

```bash
nginx -t
```
