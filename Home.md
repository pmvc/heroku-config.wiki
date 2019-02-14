# Heroku
https://github.com/heroku/heroku-buildpack-php

# Nginx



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
https://xwsoul.com/posts/761


## Reset php in location (Nginx PHP)
```
try_files @heroku-fcgi @heroku-fcgi;
```
### @heroku-fcgi
* https://github.com/heroku/heroku-buildpack-php/blob/master/conf/nginx/heroku.conf.php

