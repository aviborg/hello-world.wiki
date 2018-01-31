# Setup
The code uses the jsmn and curl libraries. To build the code these need to be installed/downloaded.

## jsmn

Clone jsmn to home folder:

`git clone https://github.com/zserge/jsmn.git`

## curl

Clone curl to home folder:

`git clone https://github.com/curl/curl.git`

Update the autoconf and libtool:

`sudo apt-get update`

`sudo apt-get install autoconf`

`sudo apt-get install libtool`

Run the curl build scripts

./buildconf

./configure

then make it:

`make`

`sudo make install`



