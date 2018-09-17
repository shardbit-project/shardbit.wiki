# Support/FAQ

This page primarily contains answers to common issues and questions that people have posed throughout the coin's life. If you can't find an answer to your question, let us know on our Discord: https://discord.gg/VXDsTpX

***

## Building on Ubuntu:

The following sections outlines the steps necessary to build the shardbitd/ShardBit-Qt executables on an Ubuntu OS.

***

**Contents**
- [Dependencies](#dependencies)
- [ShardBit Daemon](#shardbit-daemon)
- [ShardBit-QT](#shardbit-qt)

***

### Dependencies

    sudo apt-get install build-essential libtool automake autotools-dev autoconf pkg-config libssl-dev libgmp3-dev libevent-dev bsdmainutils

On at least Ubuntu 14.04+ and Debian 7+ there are generic names for the individual Boost development packages, so the following can be used to only install necessary parts of boost:

    sudo apt-get install libboost-system-dev libboost-filesystem-dev libboost-chrono-dev libboost-program-options-dev libboost-test-dev libboost-thread-dev

If that doesn't work, you can install all Boost development packages with:

    sudo apt-get install libboost-all-dev

Regarding Berkeley, we currently build using db53. You can install the necessary packages with:

    sudo apt-get install libdb5.3++-dev libdb5.3-dev

If you want to build ShardBit-Qt, make sure that the required packages for Qt development are installed. Qt 5 is necessary to build the GUI. If both Qt 4 and Qt 5 are installed, Qt 5 will be used.

To build with Qt 5, you need the following:

    sudo apt-get install libqt5gui5 libqt5core5a libqt5dbus5 qttools5-dev qttools5-dev-tools libprotobuf-dev protobuf-compiler

libqrencode (optional) can be installed with:

    sudo apt-get install libqrencode-dev

Now just clone the ShardBit source:
 
    sudo git clone https://github.com/shardbit-project/shardbit.git

***

### ShardBit Daemon

Now that all the libraries are installed, all that's necessary is to simply compile the daemon. Helpfully, we have a shell file that already includes all the necessary commands to do so:

    cd ~/shardbit
    sudo ./compile-daemon.sh

### ShardBit-QT

Now that all the libraries are installed, all that's necessary is to simply compile the GUI wallet. Helpfully, we have a shell file that already includes all the necessary commands to do so:

    cd ~/shardbit
    sudo ./compile-qt.sh