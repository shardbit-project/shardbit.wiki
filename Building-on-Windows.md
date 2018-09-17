# Support/FAQ

This page primarily contains answers to common issues and questions that people have posed throughout the coin's life. If you can't find an answer to your question, let us know on our Discord: https://discord.gg/VXDsTpX

***

## Building on Windows:

The following sections outlines the steps necessary to build the shardbitd/ShardBit-Qt executables on a Windows OS. Perhaps the easiest and most straightforward way to compile on Windows though is to cross-compile on an Ubuntu OS using MXE. As a result, that is the method that we'll be going with throughout this guide.

***

**Contents**
- [Dependencies](#dependencies)
- [ShardBit-QT](#shardbit-qt)

***

## Dependencies

    sudo apt-get install p7zip-full autoconf automake autopoint bash bison bzip2 cmake flex gettext git g++ gperf intltool libffi-dev libtool libltdl-dev libssl-dev libxml-parser-perl 
    sudo apt-get install make openssl patch perl pkg-config python ruby scons sed unzip wget xz-utils libtool-bin libgdk-pixbuf2.0-dev g++-multilib libc6-dev upx -y

Next, you'll need to clone the MXE Github repo and install the necessary tools associated, including QT5 and Boost:

    cd ~
    sudo git clone https://github.com/mxe/mxe.git

Once this is downloaded, you'll have to downgrade OpenSSL to have it be compatible with the source code currently used: 
    
    cd mxe/src
    sudo nano openssl.mk

Modify the following two lines as shown:

    $(PKG)_VERSION  := 1.x.x
    $(PKG)_VERSION  := 1.0.2o

    $(PKG)_CHECKSUM := xxx
    $(PKG)_CHECKSUM := ec3f5c9714ba0fd45cb4e087301eb1336c317e0d20b575a125050470e8089e4d

Save the file, then go back and build MXE:

    cd ..
    sudo make build-only-openssl_i686-w64-mingw32.static
    sudo make MXE_TARGETS="i686-w64-mingw32.static" boost
    sudo make MXE_TARGETS="i686-w64-mingw32.static" qttools
    sudo make MXE_TARGETS="i686-w64-mingw32.static" miniupnpc

Now download and install Berkeley-DB:

    cd ~
    sudo wget 'http://download.oracle.com/berkeley-db/db-4.8.30.NC.tar.gz'
    sudo tar zxvf db-4.8.30.NC.tar.gz
    
    cd db-4.8.30.NC/build_unix
    sudo ../dist/configure --enable-cxx --disable-shared --with-pic
    sudo make install

Now just clone the ShardBit source:
 
    sudo git clone https://github.com/shardbit-project/shardbit.git

## ShardBit-QT

Now that all the libraries are installed, all that's necessary is to simply compile the GUI wallet. Helpfully, we have a shell file that already includes all the necessary commands to do so.

    export PATH=$HOME/mxe/usr/bin:$PATH    
    sudo ./compile-win-qt.sh

    
    
    
    
