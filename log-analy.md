https://lincolnloop.com/blog/tracking-application-response-time-nginx/

https://rtcamp.com/tutorials/nginx/log-parsing/


### dian_server log format

#### nginx log_format

```
    log_format  timed_combined  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for" '
                      '$request_time $upstream_response_time';
```

#### goaccess config

```
# custom log-format
log-format %h %^[%d:%^] "%r" %s %b "%R" "%u" "%^" %T %^
date-format %d/%b/%Y
```


#### 批量分析

```shell
zcat /var/log/nginx/dian_server_access.log-*.gz | goaccess -p goaccess.conf
```