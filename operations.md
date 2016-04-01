# 運用方法メモ

## Mongo

### MongoDB接続

```
$ docker run -it --link some-mongo:mongo --rm mongo sh -c 'exec mongo "$MONGO_PORT_27017_TCP_ADDR:$MONGO_PORT_27017_TCP_PORT/test"'
```

### MongoDB Backup

```
$ docker run -it --link 3a-mongo:mongo --rm mongo sh -c 'exec mongodump --host "$MONGO_PORT_27017_TCP_ADDR" --port "$MONGO_PORT_27017_TCP_PORT" --out ./'
$ docker cp ${dockerID}:/dump ./
```


### MongoDB Restore

```
$ docker cp ./dump ${dockerID}:/dump
$ docker run -it --link 3a-mongo:mongo --rm mongo sh -c 'exec mongorestore --host "$MONGO_PORT_27017_TCP_ADDR" --port "$MONGO_PORT_27017_TCP_PORT" --out ./dump/${database}'
```