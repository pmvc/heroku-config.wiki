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

## if in location is evil
* https://xwsoul.com/posts/761
* if will let try_files *invalid*

# Reset php in location (Nginx PHP)
```
try_files @heroku-fcgi @heroku-fcgi;
```

## @heroku-fcgi
* https://github.com/heroku/heroku-buildpack-php/blob/master/conf/nginx/heroku.conf.php

## PHP / https in nginx / $_SERVER['HTTPS']
* https://gist.github.com/DaniilTomilow/95a87823eda19ea9b1e283415dc6bd0d
* https://github.com/pmvc/heroku-config/blob/master/nginx_app.conf#L89-L94

