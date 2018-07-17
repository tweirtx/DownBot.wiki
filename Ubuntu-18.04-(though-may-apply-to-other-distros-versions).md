Having issues on the ```npm install``` step on Linux? I did too! You might need to install the following packages:
* make
* autoconf
* libtool
* build-essential

To remedy this on Ubuntu and other distros that use apt or apt-get, simply run ```sudo apt-get install -y make autoconf libtool build-essential```