# Masternode Guide

Ubuntu Masternode VPS prep:

For Ubuntu Linux builds the following packages are typically needed (works well on 16.04 Ubuntu:
```sudo add-apt-repository -y ppa:bitcoin/bitcoin
sudo apt-get update
sudo apt-get -y install build-essential libtool autotools-dev autoconf pkg-config libssl-dev libevent-dev libboost-all-dev libprotobuf-dev protobuf-compiler libdb4.8-dev libdb4.8++-dev automake git

```

after that the easiest way to pull the binaries and get it up and running is to head to https://github.com/LytixChain/lytix/releases and grab the latest release:
```wget https://github.com/LytixChain/lytix/releases/download/v1.5.7/lytix-1.5.7-x86_64-linux-gnu.tar.gz
tar zxvf  lytix-1.5.7-x86_64-linux-gnu.tar.gz
cd   lytix-1.5.7
sudo cp -r * /usr/local```