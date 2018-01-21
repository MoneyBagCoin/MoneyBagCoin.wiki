For security reasons, plese made a backup of your wallet.dat before start


# QT Wallet with GUI

* Synchronized your local wallet.
* Go to _MoneyBag Nodes_ section and select _My MoneyBag Nodes_ tab
* Click on _Create..._ button
* In the Alias field, write any name your MoneyBagNode.
* In the Address field, your external IP address : port P2P (default 43210) click OK.
* Click _Copy address_ button and Send to the address 30000 MNB exactly, and wait for 20 confirmations
* Click button “Get Config” and copy the contents.
* Create or Edit a file named MoneyBagCoin.conf inside this folder
  * Windows: `C:\Users\<YOUR_USER>\Appdata\Roaming\MoneyBagCoin`
  * Mac: `~/Library/Application Support/MoneyBagCoin`
  * Linux: `~/.MoneyBagCoin`
* Replace the rpcuser, rpcpass and port field. 
* Restart the wallet and press button _Start_ your MoneyBagNode


# Linux daemon

* [Install it](https://github.com/MoneyBagCoin/MoneyBagCoin/wiki/Linux-Install) , sync and follow this commands
* `./moneybagcoind masternode genkey` (Copy the response)
* `./moneybagcoind getaccountaddress MN` (To create a new address for the MasterNode)
* Transfer 30.000 MNB to the address created on previous step and, and wait for 20 confirmations
* `./moneybagcoind masternode outputs`
* Stop the wallet with `./moneybagcoind stop`
* Edit the config with `nano ~/.MoneyBagCoin/MoneyBagCoin.conf` and add your parameters [like this example](https://github.com/MoneyBagCoin/MoneyBagCoin/blob/master/examples/MoneyBagCoin.conf)
* Start the wallet with `./moneybagcoind`
* Start the masternode with `./moneybagcoind masternode start`
* Check if you are on the masternode list `./moneybagcoind masternode list pubkey`



# Cold/Hot Wallet Setup

* Get a VPS from a provider like [DigitalOcean](https://m.do.co/c/27844ae8c478), [Vultur](https://www.vultr.com/?ref=7311163), [Amazon AWS](https://aws.amazon.com/es/), [Google GCP](https://cloud.google.com/), etc. 
   - Recommended VPS size at least 1gb RAM 
   - **It must be Ubuntu 16.04 (Xenial)**
* Make sure you have a transaction of exactly 30000 win your desktop cold wallet.

## QT Wallet Setup Part

* Synchronized your local wallet.
* Go to _MoneyBag Nodes_ section and select _MoneyBag Nodes_ tab
* Click on _Create..._ button
* In the Alias field, write any name your MoneyBagNode.
* In the Address field, VPS IP address : port P2P (default 43210) click OK.
* Click _Copy address_ button and Send to the address 30000 MNB exactly, and wait for 20 confirmations
* Click button “Get Config” and copy the contents.
* Create or Edit a file named MoneyBagCoin.conf inside this folder
  * Windows: `C:\Users\<YOUR_USER>\Appdata\Roaming\MoneyBagCoin`
  * Mac: `~/Library/Application Support/MoneyBagCoin`
  * Linux: `~/.MoneyBagCoin`
* Replace the rpcuser, rpcpass and port field.
* Restart the wallet
* Press button _Start_ to start your MoneyBagNode

## VPS Setup Part

* Log into your VPS and [install the MoneyBag daemon following this guide](https://github.com/MoneyBagCoin/MoneyBagCoin/wiki/Linux-Install)
* Wait for Synchronize it
* Stop the wallet with `./moneybagcoind stop`
* Edit the config with `nano ~/.MoneyBagCoin/MoneyBagCoin.conf` and the same config than your local wallet 
* Start the wallet with `./moneybagcoind`
* Start the Masternode with `./moneybagcoind masternode debug` you will get `masternode started remotely` response

* Check if you are on the QT Wallet Masternode list


