# Heroku
https://github.com/heroku/heroku-buildpack-php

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

## Nginx debug error log
### Error log level
* http://nginx.org/en/docs/ngx_core_module.html#error_log
* debug, info, notice, warn, error, crit, alert, or emerg.
### Debug with dokku
```
location  ~ ^/index.php/ { 
   error_log /dev/shm/debug.log debug; 
}
```
## Nginx keep alive
https://skyao.gitbooks.io/learning-nginx/content/documentation/keep_alive.html


## if in location is evil
https://xwsoul.com/posts/761

## reset php in location
try_files @heroku-fcgi @heroku-fcgi;