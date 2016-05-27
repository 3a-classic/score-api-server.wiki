# Amazon linux

```
$ ssh ec2-user@52.100.100.100  -i ~/.ssh/private.pem
$ sudo yum -y install git docker bzr
$ wget https://storage.googleapis.com/golang/go1.6.linux-amd64.tar.gz
$ sudo tar -C /usr/local -xzf go1.6.linux-amd64.tar.gz
$ mkdir $HOME/go
$ sudo usermod -aG docker ec2-user
$ sudo service docker start
$ exit
$ ssh ec2-user@52.100.100.100  -i ~/.ssh/private.pem
$ docker pull mongo
```

```
$ get mongo buckup file name as dump
$ git clone https://github.com/3a-classic/score-api-server.git
$ go get github.com/constabulary/gb/...
$ gb vendor restore ./vendor/manifest
$ gb build
```

```
$ sudo yum install nginx
$ mv /usr/share/nginx/html /usr/share/nginx/html_bk
$ git clone https://github.com/3a-classic/score-jq.git /usr/share/nginx/html
$ sudo chkconfig nginx on
$ sudo service nginx start
```

http://blog.sojiro.me/blog/2014/08/25/howto-install-ag-in-amazon-linux-ami/