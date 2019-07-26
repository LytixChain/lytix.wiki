To get on the right chain I've done the following:

1. stop lytixd or the lytix-qt
2. copy over the .lytix or the %appdata%\Lytix directory to .lytix.old or Lytix.old
3. create a new .lytix directory or Lytix directory
4. copy over my wallet.dat, lytix.conf, masternode.conf, and maxnode.conf over from the old directory to the new
5. put the bootstrap.dat in the new directory
6. start lytixd or the lytix-qt app
7. let it rebuild

very lame and very sorry for whatever has caused it

bootstrap is here: https://github.com/LytixChain/lytix/releases/download/v2.0.1/bootstrap.dat

Another method is to download the prebuilt Lytix directory and copy over the following files from your directory - https://github.com/LytixChain/lytix/releases/download/v2.0.1/lytix_dir.tar.gz:

wallet.dat
lytix.conf
masternode.conf
maxnode.conf

start up the daemon and it should synch to the blocks on the explorer http://explorer.lytixchain.org