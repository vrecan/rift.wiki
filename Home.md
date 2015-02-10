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
