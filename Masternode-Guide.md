# Masternode Guide

Ubuntu Masternode VPS prep:

For Ubuntu Linux builds the following packages are typically needed (works well on 16.04 Ubuntu:
```sudo add-apt-repository -y ppa:bitcoin/bitcoin
sudo apt-get update
sudo apt-get -y install build-essential libtool autotools-dev autoconf pkg-config libssl-dev libevent-dev libboost-all-dev libprotobuf-dev protobuf-compiler libdb4.8-dev libdb4.8++-dev automake git

```

after that the easiest way to pull the binaries and get it up and running is to head to https://github.com/LytixChain/lytix/releases and grab the latest release:
```wget https://github.com/LytixChain/lytix/releases/download/v2.0.1/https://github.com/LytixChain/lytix/releases/download/v2.0.1/lytix-2.0.1-Linux-x86_64.tar.gz
tar zxvf  lytix-2.0.1-Linux-x86_64.tar.gz
cd   lytix-2.0.1
sudo cp -r * /usr/local```

```
Method = cold client wallet + Masternode hosted on Linux

Need:

5001 LYTX
Cold client machine with Lytix wallet
Linux server running Lytix wallet

Cold client (assuming Windows, Mac, or Linux-qt):

Tools > Debug console

1. Enter ```masternode genkey``` 
2. Enter ```getaccountaddress Your_Masternode_Name```

Copy both entries and save them

Still in the cold wallet:

4. Send 5000 LYTX to the address in step 2
5. Wait a few minutes while the transaction processes
6. In the debug window type ```masternode outputs```
7. Open the masternode.conf file and enter the following below the example:

Your_Masternode_Name IP_Address_of_Your_Masternode:27071 Output_of_Step_1 Output_of_Step_6 (Make sure to include the trailing number 0 or 1 or 2, etc)
8. Save the file
9. Close the cold wallet and reopen it

On the Masternode:

10. Edit the lytix.conf file (located in the .lytix directory)
11. Enter the following replacing with your values:

rpcallowip=127.0.0.1<br>
listen=1<br>
server=1<br>
daemon=1<br>
logtimestamps=1<br>
maxconnections=256<br>
masternode=1<br>
externalip=IP_Address_of_Masternode<br>
bind=IP_Address_of_Masternode<br>
masternodeaddr=IP_Address_of_Masternode<br>
masternodeprivkey=Output_from_step_2<br>

12. Save the file
13. shutdown the client on the masternode:

```lytix-cli stop```

14. restart the wallet on the masternode

```lytixd```

On the Cold Wallet:

15. Wait for 16 confirmations of the transaction sent in step 4 - View the transaction by going to Transactions in the Cold Wallet and double-clicking the entry
16. After 16 or more transactions go to Masternodes and click on the Masternode you added
17. Click Start Alias and Confirm
18. If all is well it will show the Masternode started

It will take some time for the Masternode to become Enabled and ready for rewards. As the network grows it could take a few hours. As of this writing it will take less than an hour.