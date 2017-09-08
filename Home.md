

# Nginx

## Nginx condition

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

## Nginx multiple conditions
https://gist.github.com/jrom/1760790