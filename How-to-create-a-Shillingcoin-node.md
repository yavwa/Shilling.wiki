Welcome to the Shilling wiki!
### How to set up a node

This guide will assist you in compiling a headless client (the daemon) in Ubuntu Linux. 
This is a necessary step if you wish to set up a node of your altcoin. 
It is assumed that you are starting on a fresh Ubuntu installation.


Remember to use sudo in front of all commands if you’re not logged in as root.


## **It is case sensitive.**

Set up a swapfile if your system has less than 1.5GB of memory: 

`dd if=/dev/zero of=/swapfile bs=1024 count=1024288`

Initialize swapfile automatically on boot nano
 
`/etc/fstab`

Add this at the bottom: 
`/swapfile none swap sw 0 0`

`sudo apt-get update`

`sudo apt-get install git`

`git clone https://github.com/yavwa/Shilling`

After a short time, all files should be ready. To confirm, use the **`ls`** command.


`sudo apt-get install build-essential`


Begin by downloading and verifying the **BerkeleyDB** source package.

`wget http://download.oracle.com/berkeley-db/db-4.8.30.NC.tar.gz`

`echo '12edc0df75bf9abd7f82f821795bcee50f42cb2e5f76a6a281b85732798364ef  db-4.8.30.NC.tar.gz' | sha256sum -c`

The last command should return a value of db-4.8.30.NC.tar.gz: OK.

Next, unpack the BerkeleyDB source and compile.

`tar -xvf db-4.8.30.NC.tar.gz`

`cd db-4.8.30.NC/build_unix`

`mkdir -p build`

`BDB_PREFIX=$(pwd)/build`

`../dist/configure --disable-shared --enable-cxx --with-pic --prefix=$BDB_PREFIX`

`make install`

`cd ../..`

## OR

`sudo add-apt-repository ppa:bitcoin/bitcoin`

`sudo apt-get update`

`sudo apt-get install libdb4.8-dev libdb4.8++-dev`

The remaining dependencies can be installed with a single command.

`sudo apt-get install autoconf libtool pkg-config libboost-all-dev libssl-dev libprotobuf-dev protobuf-compiler libevent-dev libqt4-dev libcanberra-gtk-module`

`cd Shilling`

`./autogen.sh` 

(incase if doesnt, please run `chmod +x autogen.sh` then redo `./autogen.sh`)

`./configure`

`make`

`make install`


Shillingcoin-qt can now be run from the command line in any directory and launched from the Dock.