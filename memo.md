CoverAlls

[CircleCIでgoverallsする](http://qiita.com/kyokomi/items/363ee3e785311a577c20)

```
docker run --name stage-web --hostname stage-web \
  -t -d -v /home/circle/stage-web:/usr/share/nginx/html \
  -p 80:80 nginx
```