# To get on the right chain I've done the following:

0. Download the latest release 2.0.3. It has the correct checkpoints.
1. stop lytixd or the lytix-qt
2. copy over the .lytix (Linux) or the %appdata%\Lytix (Windows) directory to .lytix.old or Lytix.old
3. create a new .lytix directory or Lytix directory
4. copy over my wallet.dat, lytix.conf, masternode.conf, and maxnode.conf over from the old directory to the new
5. put the bootstrap.dat in the new directory
6. start lytixd or the lytix-qt app
7. let it rebuild

Bootstrap is here: https://github.com/LytixChain/lytix/releases/download/v2.0.3/bootstrap.dat

# Another method:

0. Download the latest release 2.0.3. It has the correct checkpoints.
1. Stop the app or the daemon
2. Move your .lytix or %APPDATA%\Lytix directory to something like .lytix_bak or Lytix_old 
3. Download the prebuilt Lytix directory https://github.com/LytixChain/lytix/releases/download/v2.0.3/lytix_dir.zip
4. Unzip the file in the same area as your old directory
5. Copy over the following files from your directory to lytix_dir

* wallet.dat
* lytix.conf
* masternode.conf
* maxnode.conf

6. Move the lytix_dir directory over to Lytix (Windows, Mac )or .lytix (Linux)
7. Start up the daemon and it should synch to the blocks on the explorer http://explorer.lytixchain.org