## Mongo guiを試してみた

### Mogno Express

参考

[Mongo Express](https://github.com/andzdroid/mongo-express)

```
$ docker run -d \
  --name mongo-express \
  --expose 80 \
  --link 3a-mongo:mongodb \
  -e 'ME_CONFIG_MONGODB_SERVER = mongodb' \
  -e 'ME_CONFIG_BASICAUTH_USERNAME = admin' \
  -e 'ME_CONFIG_BASICAUTH_PASSWORD = password' \
  -e 'VIRTUAL_HOST=**************' \
   knickers/mongo-express
```   
insertできない

## Rockmongo

[dockerhub rockmongo](https://hub.docker.com/r/webts/rockmongo/)

```
$ docker run -d \
  --name rockmongo \
  --expose 80 \
  --link 3a-mongo:db \
  -e 'VIRTUAL_HOST=***************' \
  webts/rockmongo
```

UIきたない。でも大抵のことはできる

しぶしぶrockmongoにする