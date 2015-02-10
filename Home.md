Cross compile zeromq:

##ZMQ##
```
sudo yum install epel-release
sudo yum install mingw64*
wget http://download.zeromq.org/zeromq-4.0.5.zip
unzip zeromq-4.0.5.zip
cd zeromq-4.0.5.zip
mingw64-configure configure
mingw64-make
```
You should now have a dll and objects in zmq.*/src/.libs/


##GO ENV##
```
cd /usr/local/go/src
sudo  env CGO_ENABLED=1 GOOS=windows GOARCH=amd64 CC_FOR_TARGET="i686-w64-mingw64-gcc" ./make.bash --no-clean
```


