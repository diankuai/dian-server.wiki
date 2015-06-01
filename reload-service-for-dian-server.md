
重启 python 服务
```
sudo systemctl reload dian.service
```

重启nginx
```
sudo systemctl reload nginx.service
```

重启rabbitmq
```
sudo systemctl restart rabbitmq-server.dervice
```

重启celery-worker
```
cd /home/dian/dian-server
source .ven/bin/activate
./run/run_celery_worker.sh
```
