Welcome to the heroku-config wiki!

```
location ~* \.(ico|css|js|gif|jpeg|jpg|png|woff|ttf|otf|svg|woff2|eot)$ {
    expires 30d;
    add_header Pragma public;
    add_header Cache-Control "public";
}
```
```
    if ($uri ~* ^.*?\.(ico|css|js|gif|jpeg|jpg|png|woff|ttf|otf|svg|woff2|eot)$) {
        expires 30d;
        add_header Pragma public;
        add_header Cache-Control "public";
    }
```